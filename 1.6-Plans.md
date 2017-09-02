* Delete ui/gtk3/switcher.vala:m_popup_delay_time since now switcher does not take the initial mouse pointer
* Delete deprecated DBus methods
* Delete deprecated IBus, GTK, GLib APIs
* [Delete InputContext.SetEngine](https://github.com/flatpak/flatpak/issues/675#issuecomment-292127827) 
* Delete gconf, support GSettings key names only, implement more GVariant formats in GSettings value instead of [GSettingsList](https://bugzilla.gnome.org/show_bug.cgi?id=622126)
* Move `/desktop/ibus` path to `/org/freedestkop/ibus` path for glib-compile-schemas
* Improve ProcessKeyEvent to send CommitText together due to [gtk-devel-list](https://mail.gnome.org/archives/gtk-devel-list/2017-August/msg00045.html)
* Improve ibus_input_context_set_cursor_location() for multiple monitors besides multiple screens for ZaphodHeads mode
* Use gtk_widget_set_margin_start|end() instead of set_margin_left|right
* Delete g_type_init