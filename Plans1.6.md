These features do not have the compatibility against the current IBus

* Delete deprecated DBus methods
* Delete deprecated [IBus, GTK, GLib APIs](Deprecated-APIs)
* [Delete InputContext.SetEngine](https://github.com/flatpak/flatpak/issues/675#issuecomment-292127827) 
* Delete gconf, support GSettings key names only, implement more GVariant formats in GSettings value instead of [GSettingsList](https://bugzilla.gnome.org/show_bug.cgi?id=622126). See also [GSettingsMigration](GSettingsMigration)
* Move `/desktop/ibus` path to `/org/freedesktop/ibus` path for glib-compile-schemas
* Improve ibus_input_context_set_cursor_location() for multiple monitors besides multiple screens for ZaphodHeads mode
* Use gtk_widget_set_margin_start|end() instead of set_margin_left|right
* Delete g_type_init
* Delete Super-space notification
* Delete IBusXEvent