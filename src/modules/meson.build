moduledir = get_option('libdir') / 'libfm' / 'modules'

shared_module('vfs-menu', 'vfs-menu.c',
  include_directories: [config_inc, inc_top, inc_common, include_directories('../extra')],
  dependencies: gio_deps + [menu_cache_dep],
  link_with: [libfm_lib, libfm_extra_lib],
  name_prefix: '',
  install: true,
  install_dir: moduledir,
)

shared_module('vfs-search', 'vfs-search.c',
  include_directories: [config_inc, inc_top, inc_common],
  dependencies: gio_deps,
  link_with: libfm_lib,
  name_prefix: '',
  install: true,
  install_dir: moduledir,
)

shared_module('gtk-fileprop-x-desktop', 'gtk-fileprop-x-desktop.c',
  include_directories: [config_inc, inc_top, inc_common, inc_gtk],
  dependencies: [gtk_dep] + gio_deps,
  link_with: libfm_lib,
  name_prefix: '',
  install: true,
  install_dir: moduledir,
)

shared_module('gtk-fileprop-x-shortcut', 'gtk-fileprop-x-shortcut.c',
  include_directories: [config_inc, inc_top, inc_common, inc_gtk],
  dependencies: [gtk_dep] + gio_deps,
  link_with: libfm_lib,
  name_prefix: '',
  install: true,
  install_dir: moduledir,
)

shared_module('gtk-menu-trash', 'gtk-menu-trash.c',
  include_directories: [config_inc, inc_top, inc_common, inc_gtk],
  dependencies: [gtk_dep] + gio_deps,
  link_with: [libfm_lib, libfm_gtk_lib],
  name_prefix: '',
  install: true,
  install_dir: moduledir,
)

shared_module('gtk-menu-actions', 'gtk-menu-actions.c',
  include_directories: [config_inc, inc_top, inc_common, inc_gtk],
  dependencies: [gtk_dep] + gio_deps,
  link_with: [libfm_lib, libfm_gtk_lib],
  name_prefix: '',
  install: true,
  install_dir: moduledir,
)
