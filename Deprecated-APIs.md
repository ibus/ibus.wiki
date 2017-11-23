GLib2
* g_type_init in 2.36
* g_mem_set_vtable in 2.46 for ibus-daemon --mem-profile

GTK
* GTK2 is not deprecated but do not support to build with GTK2 for ibus-x11 and ibus-ui-gtk3
* GtkAlignment in 3.14 for ibus-setup
* gtk_widget_set_margin_[left|right] in 3.14 for ibus-setup and ibus-ui-gtk3
* gtk_misc_set_padding in 3.14 for ibus-ui-gtk3
* gtk_screen_* in 3.22 for ibus-ui-gtk3
* gdk_display_list_devices in 3.0 for ibus-ui-gtk3
* gtk_menu_popup in 3.22 for ibus-ui-gtk3

dconf
* DconfClient.changed signal in 0.13.4 for ibus-dconf

vala
* pointer format of Gdk.Event in 0.24 for ibus-ui-gtk3
* name space of Gdk.x11_* in 0.24 for ibus-ui-gtk3
* name space of Gdk.X11Display in 0.24 for ibus-ui-gtk3
* <strike>workaround of [gnome#67759](https://bugzilla.gnome.org/show_bug.cgi?id=677559) in 0.18</strike>

IBus1
* ibus-gconf, ibus-dconf is not deprecated at present
* ibus_bus_list_active_engines in 1.5.3
* ibus_bus_list_active_engines_async in 1.5.3
* ibus_bus_get_use_sys_layout in 1.5.3
* ibus_bus_get_use_sys_layout_async in 1.5.3
* ibus_bus_get_use_global_engine in 1.5.3
* ibus_bus_get_use_global_engine_async in 1.5.3
* ibus_bus_is_global_engine_enabled in 1.5.3
* ibus_bus_is_global_engine_enabled_async in 1.5.3
* ibus_keymap_new in 1.3.1
* ibus_get_daemon_uid in 1.3.2
* ibus_free_strv in 1.3.2
* org.freedesktop.IBus.GetAddress in 1.5.3
* org.freedesktop.IBus.CurrentInputContext in 1.5.3
* org.freedesktop.IBus.ListEngines in 1.5.3
* org.freedesktop.IBus.ListActiveEngines in 1.5.3
* org.freedesktop.IBus.GetUseSysLayout in 1.5.3
* org.freedesktop.IBus.GetUseGlobalEngine in 1.5.3
* org.freedesktop.IBus.IsGlobalEngineEnabled in 1.5.3
* org.freedesktop.IBus.GetGlobalEngine in 1.5.3
* setup.EngineTreeView is not deprecated but setup.EngineDialog is available in GTK 3.16 for ibus-setup
