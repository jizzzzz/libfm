project('libfm', 'c',
  version: '1.4.0',
  license: 'LGPL-2.1-or-later',
  meson_version: '>=0.61.0',
  default_options: [
    'c_std=gnu99',
    'warning_level=1',
  ],
)

# API/ABI version used for the public include path (libfm-1.0) and man pages,
# distinct from the project (release) version.
fmlibver = '1.0'

version_arr = meson.project_version().split('.')
fm_version_major = version_arr[0]
fm_version_minor = version_arr[1]
fm_version_micro = version_arr[2]

# libtool -version-info style ABI version (current:revision:age), shared by
# libfm, libfm-extra and libfm-gtk3. On Linux this maps to
# soname = current - age, full version = (current-age).age.revision
abi_current = 6
abi_revision = 0
abi_age = 2
abi_soversion = (abi_current - abi_age).to_string()
abi_version = '@0@.@1@.@2@'.format(abi_current - abi_age, abi_age, abi_revision)

cc = meson.get_compiler('c')
i18n = import('i18n')
pkgconfig = import('pkgconfig')
gnome = import('gnome')

# Absolute install directories, needed to bake paths into the binaries as
# -D defines (datadir/libdir/sysconfdir are relative-to-prefix by default).
prefix_abs = get_option('prefix')
datadir_abs = prefix_abs / get_option('datadir')
libdir_abs = prefix_abs / get_option('libdir')
sysconfdir_abs = prefix_abs / get_option('sysconfdir')
localedir_abs = datadir_abs / 'locale'
libfm_datadir_abs = datadir_abs / 'libfm'
libfm_uidir_abs = libfm_datadir_abs / 'ui'
libfm_themedir_abs = libfm_datadir_abs / 'images'
libfm_moduledir_abs = libdir_abs / 'libfm' / 'modules'

gio_modules_version = '>=2.26.0'
glib_dep = dependency('glib-2.0', version: gio_modules_version)
gobject_dep = dependency('gobject-2.0')
gthread_dep = dependency('gthread-2.0')
gio_dep = dependency('gio-2.0', version: gio_modules_version)
gio_unix_dep = dependency('gio-unix-2.0', version: gio_modules_version)

m_dep = cc.find_library('m', required: false)
dl_dep = cc.find_library('dl', required: false)

gtk_dep = dependency('gtk+-3.0', version: '>=3.0')
pango_dep = dependency('pango', version: '>=1.16.0')
cairo_dep = dependency('cairo', version: '>=1.8.0')
if cc.has_argument('-Wno-deprecated-declarations')
  add_project_arguments('-Wno-deprecated-declarations', language: 'c')
endif

menu_cache_dep = dependency('libmenu-cache', version: '>=0.4.0')

# Warn (rather than fail) on implicit function declarations, matching the
# autotools build; not all compilers still accept the old spelling.
foreach flag : ['-Werror-implicit-function-declaration']
  if cc.has_argument(flag)
    add_project_arguments(flag, language: 'c')
  endif
endforeach

# Modules must not have undefined symbols at link time.
if cc.has_link_argument('-Wl,-z,defs')
  add_project_link_arguments('-Wl,-z,defs', language: 'c')
endif

gettext_package = 'libfm'

conf = configuration_data()
conf.set_quoted('PACKAGE_VERSION', meson.project_version())
conf.set_quoted('GETTEXT_PACKAGE', gettext_package)
conf.set10('HAVE_DECL_ENVIRON', cc.has_header_symbol('unistd.h', 'environ'))

add_project_arguments('-D_LARGEFILE_SOURCE', '-D_REENTRANT', '-D_FILE_OFFSET_BITS=64',
  language: 'c')
conf.set('_LARGEFILE64_SOURCE', 1)
conf.set('_FILE_OFFSET_BITS', 64)

if get_option('debug')
  add_project_arguments('-DG_ENABLE_DEBUG', language: 'c')
else
  add_project_arguments('-DG_DISABLE_ASSERT', '-DG_DISABLE_CHECKS', '-DG_DISABLE_CAST_CHECKS',
    language: 'c')
endif

add_project_arguments(
  '-DHAVE_CONFIG_H',
  '-DPACKAGE_LOCALE_DIR="' + localedir_abs + '"',
  '-DPACKAGE_DATA_DIR="' + libfm_datadir_abs + '"',
  '-DPACKAGE_MODULES_DIR="' + libfm_moduledir_abs + '"',
  '-DPACKAGE_UI_DIR="' + libfm_uidir_abs + '"',
  '-DPACKAGE_THEME_DIR="' + libfm_themedir_abs + '"',
  language: 'c',
)
configure_file(output: 'config.h', configuration: conf)
config_inc = include_directories('.')

# Combined "GIO_CFLAGS/GIO_LIBS" bundle, matching configure.ac's PKG_CHECK_MODULES(GIO, ...).
gio_deps = [glib_dep, gobject_dep, gthread_dep, gio_dep, gio_unix_dep]

# pkgconfig Cflags: only add an explicit -I when headers don't land on a
# compiler's default search path (mirrors configure.ac's FMINCLUDEADD).
if get_option('includedir') == 'include' and get_option('prefix') == '/usr'
  fmincludeadd = []
else
  fmincludeadd = ['-I' + get_option('prefix') / get_option('includedir')]
endif

subdir('src')
subdir('data')
subdir('po')

summary({
  'prefix': get_option('prefix'),
  'sysconfdir': get_option('sysconfdir'),
  'debug': get_option('debug'),
}, section: 'Configuration')
