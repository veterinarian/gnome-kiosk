control_panel_app_id = 'org.gnome.Kiosk.ControlPanel'

control_panel_config = configuration_data()
control_panel_config.set('LOCALEDIR', localedir)
control_panel_config.set('GETTEXT_PACKAGE', meson.project_name())
control_panel_config.set('CONTROL_PANEL_APP_ID', control_panel_app_id)

configure_file(
  input: 'control-panel.py.in',
  output: 'gnome-kiosk-control-panel',
  configuration: control_panel_config,
  install: true,
  install_dir: get_option('bindir'),
  install_mode: 'rwxr-xr-x',
)

i18n.merge_file(
  input: control_panel_app_id + '.desktop.in',
  output: '@BASENAME@',
  type: 'desktop',
  po_dir: po_dir,
  install: true,
  install_dir: join_paths(get_option('datadir'), 'applications'),
)
