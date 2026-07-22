inc_top = include_directories('.')
inc_common = include_directories('base', 'job')
inc_gtk = include_directories('gtk')

pkgincludesubdir = 'libfm-' + fmlibver

# Only export the public "fm_*" API from the shared libraries, matching the
# old libtool "-export-symbols-regex ^fm" behaviour (keeps internal "_fm_*"
# helpers out of the ABI / debian/*.symbols files).
symbol_map = meson.current_source_dir() / 'libfm.map'
if cc.has_link_argument('-Wl,--version-script=' + symbol_map)
  symbol_link_args = ['-Wl,--version-script=' + symbol_map]
else
  symbol_link_args = []
endif

glib_compat_sources = files(
  'glib-compat.c',
  'glib-compat.h',
)

base_sources = files(
  'base/fm-action.c',
  'base/fm-app-info.c',
  'base/fm-archiver.c',
  'base/fm-bookmarks.c',
  'base/fm-config.c',
  'base/fm-dummy-monitor.c',
  'base/fm-file.c',
  'base/fm-file-info.c',
  'base/fm-file-launcher.c',
  'base/fm-folder.c',
  'base/fm-folder-config.c',
  'base/fm-icon.c',
  'base/fm-list.c',
  'base/fm-mime-type.c',
  'base/fm-module.c',
  'base/fm-monitor.c',
  'base/fm-nav-history.c',
  'base/fm-path.c',
  'base/fm-templates.c',
  'base/fm-terminal.c',
  'base/fm-thumbnail-loader.c',
  'base/fm-thumbnailer.c',
  'base/fm-utils.c',
)

job_sources = files(
  'job/fm-deep-count-job.c',
  'job/fm-dir-list-job.c',
  'job/fm-file-info-job.c',
  'job/fm-file-ops-job.c',
  'job/fm-file-ops-job-change-attr.c',
  'job/fm-file-ops-job-delete.c',
  'job/fm-file-ops-job-xfer.c',
  'job/fm-job.c',
  'job/fm-simple-job.c',
)

fm_marshal = gnome.genmarshal('fm-marshal',
  sources: 'base/fm-marshal.list',
  prefix: 'fm_marshal',
  install_header: true,
  install_dir: get_option('includedir') / pkgincludesubdir,
)

libfm_extra_sources = files('extra/fm-xml-file.c')

libfm_extra_lib = library('fm-extra', libfm_extra_sources,
  include_directories: config_inc,
  dependencies: gio_deps,
  link_args: symbol_link_args,
  link_depends: symbol_map,
  version: abi_version,
  soversion: abi_soversion,
  install: true,
)

configure_file(
  input: 'fm-version.h.in',
  output: 'fm-version.h',
  configuration: {
    'FM_VERSION_MAJOR': fm_version_major,
    'FM_VERSION_MINOR': fm_version_minor,
    'FM_VERSION_MICRO': fm_version_micro,
  },
  install: true,
  install_dir: get_option('includedir') / pkgincludesubdir,
)

libfm_extra_headers = files(
  'fm-extra.h',
  'extra/fm-xml-file.h',
)

install_symlink('libfm',
  pointing_to: pkgincludesubdir,
  install_dir: get_option('includedir'),
)

libfm_sources = files('fm.c') + glib_compat_sources + base_sources + job_sources + fm_marshal

libfm_lib = library('fm', libfm_sources,
  include_directories: [config_inc, inc_common],
  dependencies: gio_deps + [menu_cache_dep, m_dep, dl_dep],
  link_args: symbol_link_args,
  link_depends: symbol_map,
  version: abi_version,
  soversion: abi_soversion,
  install: true,
)

libfm_headers = files(
  'fm.h',
  'fm-seal.h',
  'base/fm-action.h',
  'base/fm-app-info.h',
  'base/fm-archiver.h',
  'base/fm-bookmarks.h',
  'base/fm-config.h',
  'base/fm-dummy-monitor.h',
  'base/fm-file.h',
  'base/fm-file-info.h',
  'base/fm-file-launcher.h',
  'base/fm-folder.h',
  'base/fm-folder-config.h',
  'base/fm-icon.h',
  'base/fm-list.h',
  'base/fm-mime-type.h',
  'base/fm-module.h',
  'base/fm-monitor.h',
  'base/fm-nav-history.h',
  'base/fm-path.h',
  'base/fm-templates.h',
  'base/fm-terminal.h',
  'base/fm-thumbnail-loader.h',
  'base/fm-thumbnailer.h',
  'base/fm-utils.h',
  'job/fm-deep-count-job.h',
  'job/fm-dir-list-job.h',
  'job/fm-file-info-job.h',
  'job/fm-file-ops-job.h',
  'job/fm-file-ops-job-change-attr.h',
  'job/fm-file-ops-job-delete.h',
  'job/fm-file-ops-job-xfer.h',
  'job/fm-job.h',
  'job/fm-simple-job.h',
)

install_headers(libfm_headers + libfm_extra_headers, subdir: pkgincludesubdir)

fm_gtk_marshal = gnome.genmarshal('fm-gtk-marshal',
  sources: 'gtk/fm-gtk-marshal.list',
  prefix: 'fm_marshal',
  install_header: true,
  install_dir: get_option('includedir') / pkgincludesubdir,
)

exo_sources = files(
  'gtk/exo/exo-icon-view.c',
  'gtk/exo/exo-private.c',
  'gtk/exo/exo-tree-view.c',
  'gtk/exo/exo-icon-view.h',
  'gtk/exo/exo-private.h',
  'gtk/exo/exo-tree-view.h',
  'gtk/exo/exo-marshal.c',
  'gtk/exo/exo-string.c',
  'gtk/exo/exo-marshal.h',
  'gtk/exo/exo-string.h',
)

gtk_compat_sources = glib_compat_sources + files('gtk-compat.c', 'gtk-compat.h')

libfm_gtk_sources = files('fm-gtk.c') + gtk_compat_sources + exo_sources + files(
  'gtk/fm-app-chooser-combo-box.c',
  'gtk/fm-app-chooser-dlg.c',
  'gtk/fm-app-menu-view.c',
  'gtk/fm-cell-renderer-pixbuf.c',
  'gtk/fm-cell-renderer-text.c',
  'gtk/fm-clipboard.c',
  'gtk/fm-dir-tree-model.c',
  'gtk/fm-dir-tree-view.c',
  'gtk/fm-dnd-auto-scroll.c',
  'gtk/fm-dnd-dest.c',
  'gtk/fm-dnd-src.c',
  'gtk/fm-file-menu.c',
  'gtk/fm-file-properties.c',
  'gtk/fm-folder-model.c',
  'gtk/fm-folder-view.c',
  'gtk/fm-gtk-file-launcher.c',
  'gtk/fm-gtk-utils.c',
  'gtk/fm-icon-pixbuf.c',
  'gtk/fm-menu-tool-item.c',
  'gtk/fm-path-bar.c',
  'gtk/fm-path-entry.c',
  'gtk/fm-places-model.c',
  'gtk/fm-places-view.c',
  'gtk/fm-progress-dlg.c',
  'gtk/fm-side-pane.c',
  'gtk/fm-standard-view.c',
  'gtk/fm-tab-label.c',
  'gtk/fm-thumbnail.c',
) + fm_gtk_marshal

libfm_gtk_lib = library('fm-gtk3', libfm_gtk_sources,
  include_directories: [config_inc, inc_common, inc_gtk],
  dependencies: [gtk_dep, pango_dep, cairo_dep, menu_cache_dep, m_dep] + gio_deps,
  link_with: libfm_lib,
  link_args: symbol_link_args,
  link_depends: symbol_map,
  version: abi_version,
  soversion: abi_soversion,
  install: true,
)

libfm_gtk_headers = files(
  'fm-gtk.h',
  'gtk/fm-app-chooser-combo-box.h',
  'gtk/fm-app-chooser-dlg.h',
  'gtk/fm-app-menu-view.h',
  'gtk/fm-cell-renderer-pixbuf.h',
  'gtk/fm-cell-renderer-text.h',
  'gtk/fm-clipboard.h',
  'gtk/fm-dir-tree-model.h',
  'gtk/fm-dir-tree-view.h',
  'gtk/fm-dnd-auto-scroll.h',
  'gtk/fm-dnd-dest.h',
  'gtk/fm-dnd-src.h',
  'gtk/fm-file-menu.h',
  'gtk/fm-file-properties.h',
  'gtk/fm-folder-model.h',
  'gtk/fm-folder-view.h',
  'gtk/fm-gtk-file-launcher.h',
  'gtk/fm-gtk-utils.h',
  'gtk/fm-icon-pixbuf.h',
  'gtk/fm-menu-tool-item.h',
  'gtk/fm-path-bar.h',
  'gtk/fm-path-entry.h',
  'gtk/fm-places-model.h',
  'gtk/fm-places-view.h',
  'gtk/fm-progress-dlg.h',
  'gtk/fm-side-pane.h',
  'gtk/fm-sortable.h',
  'gtk/fm-standard-view.h',
  'gtk/fm-tab-label.h',
  'gtk/fm-thumbnail.h',
)

install_headers(libfm_gtk_headers, subdir: pkgincludesubdir)

pkgconfig.generate(libfm_lib,
  filebase: 'libfm',
  name: 'libfm',
  description: 'A glib/gio-based lib used to develop file managers providing some file management utilities.',
  requires: ['gthread-2.0', 'gio-unix-2.0', 'glib-2.0 >= 2.22.0'],
  extra_cflags: fmincludeadd,
)

pkgconfig.generate(libfm_gtk_lib,
  filebase: 'libfm-gtk3',
  name: 'libfm-gtk3',
  description: 'A glib/gio-based lib used to develop file managers providing some file management utilities and related-widgets missing in gtk+/glib.',
  requires: ['gtk+-3.0', 'gthread-2.0', 'gio-unix-2.0', 'libfm >= ' + meson.project_version()],
  extra_cflags: fmincludeadd,
)

pkgconfig.generate(libfm_extra_lib,
  filebase: 'libfm-extra',
  name: 'libfm-extra',
  description: 'A glib/gio-based lib used to develop file managers providing some file management utilities.',
  requires: ['glib-2.0 >= 2.22.0'],
  extra_cflags: fmincludeadd,
)

subdir('modules')
