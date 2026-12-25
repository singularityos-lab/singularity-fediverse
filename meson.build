project('singularity-fediverse', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-fediverse"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')
foundation_widget = get_option('foundation_widget')
foundation_plugin = get_option('foundation_plugin')
widget_dir = get_option('libdir') / 'singularity' / 'widgets'
plugin_dir = get_option('libdir') / 'singularity' / 'plugins' / 'fediverse-unread'

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep    = dependency('sit-1')
  gee_dep    = dependency('gee-0.8')
  gio_dep    = dependency('gio-2.0')
  soup_dep   = dependency('libsoup-3.0')
  json_dep   = dependency('json-glib-1.0')
  secret_dep = dependency('libsecret-1')
  posix_dep  = meson.get_compiler('vala').find_library('posix')
  math_dep   = meson.get_compiler('c').find_library('m')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif
  core = files('legacy/src/html.vala', 'legacy/src/model.vala', 'legacy/src/oauth.vala', 'legacy/src/requests.vala', 'legacy/src/drafts.vala')

  executable('singularity-fediverse',
    core + files(
      'legacy/src/accounts.vala',
      'legacy/src/client.vala',
      'legacy/src/session.vala',
      'legacy/src/widgets.vala',
      'legacy/src/timeline.vala',
      'legacy/src/compose.vala',
      'legacy/src/filters_view.vala',
      'legacy/src/unread.vala',
      'legacy/src/window.vala',
      'legacy/src/app.vala',
      'legacy/src/agent_intents.vala',
    ),
    dependencies: [gtk_dep, gee_dep, gio_dep, soup_dep, json_dep, secret_dep, posix_dep, math_dep, libsingularity_dep],
    install: true
  )

  test_deps = [gee_dep, gio_dep, json_dep, math_dep]
  fixtures = 'FEDIVERSE_FIXTURES=' + meson.current_source_dir() / 'fediverse' / 'tests' / 'fixtures'

  html_test = executable('html-test', core + files('legacy/tests/html_test.vala'), dependencies: test_deps)
  test('html', html_test)

  api_test = executable('api-test', core + files('legacy/tests/api_test.vala'), dependencies: test_deps)
  test('api', api_test, env: [fixtures])

  oauth_test = executable('oauth-test', core + files('legacy/src/accounts.vala', 'legacy/tests/oauth_test.vala'), dependencies: test_deps + [secret_dep, posix_dep])
  test('oauth', oauth_test)

  shared_module('fediverse-unread',
    files('legacy/plugin/unread_plugin.vala'),
    dependencies: [gtk_dep, json_dep, libsingularity_dep, dependency('libpeas-2')],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'plugins' / 'fediverse-unread'
  )
  shared_module('singularity-fediverse-widget',
    files('legacy/widget/mentions_widget.vala'),
    dependencies: [gtk_dep, json_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
else
  if foundation_binary == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-fediverse', check: true)
    custom_target('singularity-fediverse',
      output: 'singularity-fediverse',
      command: [find_program('foundationc'), 'build', meson.current_source_dir() / 'singularity-fediverse',
                '--backend', 'llvm', '-o', '@OUTPUT@'],
      build_always_stale: true,
      build_by_default: true,
      install: true,
      install_dir: get_option('bindir')
    )
  else
    install_data(foundation_binary,
      rename: 'singularity-fediverse',
      install_mode: 'rwxr-xr-x',
      install_dir: get_option('bindir')
    )
  endif

  if foundation_widget == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
    widget_bundle = custom_target('widget-bundle',
      output: 'widget-bundle',
      command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'widget',
                '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
      build_always_stale: true
    )
    custom_target('widget-module',
      input: widget_bundle,
      output: 'libsingularity-fediverse-widget.so',
      command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_fediverse_widget.so', '@OUTPUT@'],
      build_by_default: true,
      install: true,
      install_dir: widget_dir
    )
  else
    install_data(foundation_widget,
      rename: 'libsingularity-fediverse-widget.so',
      install_mode: 'rwxr-xr-x',
      install_dir: widget_dir
    )
  endif

  if foundation_plugin == ''
    run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'plugin', check: true)
    plugin_bundle = custom_target('plugin-bundle',
      output: 'plugin-bundle',
      command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'plugin',
                '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
      build_always_stale: true
    )
    custom_target('plugin-module',
      input: plugin_bundle,
      output: 'libfediverse-unread.so',
      command: ['cp', '@INPUT@' / 'lib' / 'libfediverse_unread.so', '@OUTPUT@'],
      build_by_default: true,
      install: true,
      install_dir: plugin_dir
    )
  else
    install_data(foundation_plugin,
      rename: 'libfediverse-unread.so',
      install_mode: 'rwxr-xr-x',
      install_dir: plugin_dir
    )
  endif
endif

install_data('plugin/fediverse-unread.plugin',
  install_dir: plugin_dir
)

install_data('widget/dev.sinty.fediverse.mentions.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.fediverse.service.in',
  output: 'dev.sinty.fediverse.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.fediverse.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/share-targets/dev.sinty.fediverse.post.ini',
  install_dir: get_option('datadir') / 'singularity' / 'share-targets'
)

install_data('data/icons/dev.sinty.fediverse.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.fediverse.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
