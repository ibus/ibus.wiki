Setup Wayland Desktop Environment
=================================

> _The examples use `dnf` command to install each desktop environment in Fedora. You would use the different ways in other distro._

* ### [Weston desktop environment](#weston)
* ### [GNOME Wayland desktop environment](#gnome)
* ### [Plasma Wayland desktop environment (KDE)](#kde)
* ### [Sway desktop environment](#sway)
* ### [Hyprland desktop environment](#hyprland)
* ### [COSMIC desktop environment](#cosmic)
* ### [Labwc desktop environment](#labwc)
* ### [XFCE desktop environment](#xfce)
* ### [Budgie desktop environment](#budgie)
* ### [LXQt desktop environment](#lxqt)
* ### [Niri desktop environment](#niri)


<h2 id="weston">Weston desktop environment</h2>

I don’t remember the detail but I think Weston supports the Wayland input-method protocol version 1 and the `weston.ini` file can allow the one command in **“input-method”** section and IBus has provided `ibus-wayland` in a libexec directory.

    % cat ~/.config/weston.ini
    [input-method]
    path=/var/tmp/ibus-weston
    
    % cat /var/tmp/ibus-weston
    #!/bin/sh
    ibus-daemon --xim &
    sleep 3
    /usr/libexec/ibus-wayland

    % chmod 755 /var/tmp/ibus-weston


<h2 id="gnome">GNOME Wayland desktop environment</h2>

GNOME-Shell can connect ibus-daemon with D-Bus methods without using the Wayland input-method protocols. GNOME-Shell also performs the panel feature instead of the IBus panel component. It executes ibus-daemon with **“–panel disable”** option via systemd.

    % grep -i ibus /usr/lib/systemd/user/org.freedesktop.IBus.session.GNOME.service
    Description=IBus Daemon for GNOME
    ExecStart=sh -c 'exec /usr/bin/ibus-daemon --panel disable $([ "$XDG_SESSION_TYPE" = "x11" ] && echo "--xim")'
    BusName=org.freedesktop.IBus
<br />

    1. Run `gnome-control-center keyboard` command to launch the desktop setting application
    2. Click "Compose Key" button in the "Special Character Entry" section
    3. Enable "Compose Key" check button and choose a compose key button in the "Compose Key" section


<h2 id="kde">Plasma Wayland desktop environment (KDE)</h2>

Plasma Wayland supports the Wayland input-method protocol version 1 and IBus has supported it since version [1.5.29](https://github.com/ibus/ibus/releases/tag/1.5.29). IBus provides `/usr/share/applications/org.freedesktop.IBus.Panel.Wayland.Gtk3.desktop` file which can be loaded by the Plasma configurations. You can follow the setup below. Alternatively, `run ibus start --type kde-wayland` command manually. (You also would like to add `--verbose` option for `ibus start` command.)

    % sudo dnf group install kde-desktop
<br />

    1. Run systemsettings command to launch the desktop setting application
    2. Select “Keyboard” -> “Virtual Keyboard” section
    3. Select “IBus Wayland” icon and click “Apply” button
<br />
 
    1. Run systemsettings command to launch the desktop setting application
    2. Select “Keyboard” -> “Keyboard” section
    3. Enable “Configure keyboard options” check button
    4. Open “Position of Compose key” pull down menu and enable some check buttons
    5. Click “Apply” button


<h2 id="sway">Sway desktop environment</h2>

Sway supports the Wayland input-method protocol version 2 and IBus will support it in 1.5.32. You can follow the setup below or run `ibus start --type wayland` command by manual. I use waybar since swaybar does not support `StatusNotifier` yet to show the IBus panel icon.

> _Users can enable IBus without the desktop configurations with the input-method protocol version 2 against version 1 (I.e. the `--type kde-wayland` works for the KDE specific operations and the `--type wayland` option runs for input-method version 2.). The version 2 also supports the different serial timing, customizing key repeating rate, multiple seats but it dropped to support the customizing preedit colors which was supported in the text-input protocol version 1 and input -method protocol version 1._

    % sudo dnf group list --hidden
    % sudo dnf group install swaywm
<br />
    
    % cat ~/.config/sway/config
    include "/etc/sway/config"
    
    # IBus uses Super-space to show the IME switcher popup.
    unbindsym $mod+Shift+space
    bindsym $mod+Shift+backslash floating toggle
    
    unbindsym $mod+space
    bindsym $mod+backslash focus mode_toggle
    
    
    input * {
      xkb_layout "us"
      xkb_variant ","
      xkb_options "ctrl:swapcaps,compose:rctrl"
    }
    
    
    bar {
      swaybar_command waybar
    }
    
    exec_always ibus start --type wayland
<br />

    % cat ~/.config/foot/foot.ini
    [main]
    font=monospace:size=12


<h2 id="hyprland">Hyprland desktop environment</h2>

Hyprland supports the Wayland input-method protocol version 2 and IBus will support it in 1.5.32. You can follow the setup below or run `ibus start --type wayland` command by manual. Since Hyprland locks the `~/.config/hypr/hyprland.conf` file, seems users cannot override the configuration file. To unlock the file, you might need to comment out the line of **“autogenerated=1”** in the `hyprland.conf` file until you complete to modify the file for the IBus configuration.

    % sudo dnf copr enable mbaldessari/hyprland
    % sudo dnf install hyprland
<br />
    
    < Log into the Hyprland desktop session to generate the default hyprland.conf file and comment out "autogenerated" line below. >
    
    % ls ~/.config/hypr/hyprland.conf
    ~/.config/hypr/hyprland.conf
    % vi ~/.config/hypr/hyprland.conf
    # autogenerated=1
    
    exec-once = waybar
    exec-once = ibus start --type wayland
    
    input {
        kb_layout = us
        kb_variant =
        kb_model =
        kb_options = ctrl:swapcaps,compose:rctrl
        kb_rules =
    
        follow_mouse = 1
    
        sensitivity = 0 # -1.0 - 1.0, 0 means no modification.
    
        touchpad {
            natural_scroll = false
        }
    }
<br />
    
    % cat ~/.config/kitty/kitty.conf
    font_family family="Source Code Pro"


<h2 id="cosmic">COSMIC desktop environment</h2>

COSMIC supports the Wayland input-method protocol version 2 and IBus will support it in 1.5.32. You can follow the setup below or run `ibus start --type wayland` command by manual. You could disable `Super-space` key of the conflicted COSMIC keybinding with `cosmic-settings` utilty -> "Input devices" section -> "Keyboard" section -> "View and customize shortcuts" in "Keyboard shortcuts" section -> "System" -> "Switch keyboard language input source".

    % sudo dnf group list --hidden
    % sudo dnf group install cosmic-desktop
<br />
    
    % cat ~/.config/cosmic/com.system76.CosmicComp/v1/xkb_config
    (
        rules: "",
        model: "pc105",
        layout: "us",
        variant: "",
        options: Some(",ctrl:swapcaps,compose:rctrl"),
        repeat_delay: 600,
        repeat_rate: 25,
    )
    
    % cat ~/.config/autostart/org.freedesktop.IBus.Panel.Wayland.Gtk3.desktop 
    [Desktop Entry]
    # IBus Wayland is a branding name but not translatable.
    Name=IBus Wayland
    Exec=ibus start --type wayland
    Type=Application
    Icon=ibus
    NoDisplay=true
    X-Desktop-File-Install-Version=0.27
    OnlyShowIn=COSMIC


<h2 id="labwc">Labwc desktop environment</h2>

Labwc supports the Wayland input-method protocol version 2 and IBus will support it in 1.5.32. You can follow the setup below or run `ibus start --type wayland` command by manual. Labwc does not provide the session configuration(`/etc/xdg/labwc`) by default and it's available in `/usr/share/doc/labwc` directory and labwc-config(5).

    % sudo dnf install labwc-session waybar alacritty
<br />

    % cat ~/.config/labwc/autostart 
    waybar &
    sleep 1
    ibus start --type wayland
    
    % cat ~/.config/labwc/environment 
    XKB_DEFAULT_LAYOUT=us
    XKB_DEFAULT_OPTIONS=ctrl:swapcaps,compose:rctrl
    
    % cp /usr/share/doc/labwc/menu.xml ~/.config/labwc/.
    
    % cat ~/.config/labwc/rc.xml
    <?xml version="1.0"?>
    <!-- Refer /usr/share/doc/labwc/rc.xml.all -->
    
    <labwc_config>
      <desktops number="2" popupTime="500" prefix="ws" />
    
      <keyboard>
        <numlock>on</numlock>
        <layoutScope>global</layoutScope>
        <repeatRate>25</repeatRate>
        <repeatDelay>600</repeatDelay>
        <keybind key="A-Tab">
          <action name="NextWindow" />
        </keybind>
        <keybind key="W-Return">
          <action name="Execute" command="alacritty" />
        </keybind>
        <keybind key="A-F3">
          <action name="Execute" command="bemenu-run" />
        </keybind>
        <keybind key="A-F4">
          <action name="Close" />
        </keybind>
        <keybind key="A-Space">
          <action name="ShowMenu" menu="client-menu" atCursor="no" />
        </keybind>
        <!-- Disable for IBus IME Switcher
        <keybind key="W-Space">
          <action name="ShowMenu" menu="client-list-combined-menu" />
          <position>
            <x>center</x> 
            <y>center</y>
          </position>
        </keybind>
        -->
      </keyboard>
    
      <mouse>
        <context name="Frame">
          <mousebind button="Left" action="Press">
            <action name="Focus" />
            <action name="Raise" />
          </mousebind>
          <mousebind button="Left" action="Drag">
            <action name="Move" />
          </mousebind>
        </context>
        <context name="TitleBar">
          <mousebind button="Left" action="Press">
            <action name="Focus" />
            <action name="Raise" />
          </mousebind>
          <mousebind button="Left" action="Drag">
            <action name="Move" />
          </mousebind>
          <mousebind button="Right" action="Click">
            <action name="ShowMenu" menu="client-menu" />
          </mousebind>
        </context>
        <context name="Root">
          <mousebind button="Left" action="Press">
            <action name="ShowMenu" menu="root-menu" />
          </mousebind>
          <mousebind button="Right" action="Press">
            <action name="ShowMenu" menu="root-menu" />
          </mousebind>
          <mousebind direction="Up" action="Scroll">
            <action name="GoToDesktop" to="left" wrap="yes" />
          </mousebind>
          <mousebind direction="Down" action="Scroll">
            <action name="GoToDesktop" to="right" wrap="yes" />
          </mousebind>
        </context>
      </mouse>
    
    </labwc_config>


<h2 id="xfce">XFCE desktop environment</h2>

XFCE 4.20 supports the Wayland input-method protocol version 2 (based on Labwc in Fedora). You can follow the setup below or run `ibus start --type wayland` command by manual. XFCE does not use the default Labwc user configuration but the XFCE specific one:

    % sudo dnf group list --hidden
    % sudo dnf group install xfce-desktop
    % sudo dnf install xfce4-session-wayland-session
<br />

    % cat ~/.config/xfce4/labwc/autostart
    ibus start --type wayland
    
    % cat ~/.config/xfce4/labwc/environment
    XKB_DEFAULT_LAYOUT=us
    XKB_DEFAULT_OPTIONS=ctrl:swapcaps,compose:rctrl
    XCURSOR_THEME=Adwaita


<h2 id="budgie">Budgie desktop environment</h2>

Budgie 10.10 supports the Wayland input-method protocol version 2. You can follow the setup below or run `ibus start --type wayland` command by manual. You could configure Compose keys with `budgie-control-center` utility -> "Keyboard" -> "Compose Key". 

    % sudo dnf group list --hidden
    % sudo dnf group install budgie-desktop
<br />

    % cat ~/.config/budgie-desktop/labwc/autostart
    ibus start --type wayland

Unfortunately budgie-session(budgie-session-binary) sets [QT_IM_MODULE=ibus](https://github.com/BuddiesOfBudgie/budgie-session/blob/main/gnome-session/main.c#L601) but it would be an old configuration for Xorg and XKB options configuration is not provided yet.
You could have a custom enviroment file and use [a workaround](https://github.com/BuddiesOfBudgie/budgie-desktop/issues/882) not to override your customization with `chmod` command below.

I'd suggest to set `QT_IM_MODULES` for Wayland below.

    % cat ~/.config/budgie-desktop/labwc/environment
    XKB_DEFAULT_LAYOUT=us,pt
    XKB_DEFAULT_OPTIONS=grp:alt_shift_toggle,ctrl:swapcaps,compose:rctrl
    XCURSOR_THEME=default
    XCURSOR_SIZE=24
    QT_IM_MODULES=wayland;ibus
    % chmod 444 ~/.config/budgie-desktop/labwc/environment


<h2 id="lxqt">LXQt desktop environment</h2>

LXQt Wayland switches the default compositor Labwc to Miriway in Fedora 44 but IBus has a problem with Miriway at present. It works if you add the `compositor=labwc` line to "[General]" tag in `~/.config/lxqt/session.conf` file and install labwc packages additionally.

    % sudo dnf group list --hidden
    % sudo dnf group install lxqt-desktop
    % sudo dnf group install lxqt-labwc-session
<br />

    % cat ~/.config/lxqt/session.conf
    [General]
    __userfile__=true
    compositor=labwc    
    
    % cat ~/.config/lxqt/labwc/environment
    XKB_DEFAULT_LAYOUT=us
    XKB_DEFAULT_OPTIONS=ctrl:swapcaps,compose:rctrl
    
    % echo "ibus start --type wayland" >> ~/.config/lxqt/labwc/autostart


<h2 id="niri">Niri desktop environment</h2>

Niri supports the Wayland input-method protocol version 2. You can follow the setup below or run `ibus start --type wayland` command by manual. Once you start the Niri session, the user configuration file is `~/.config/niri/config.kdl`. Unfortunately `spawn-at-startup` and `spawn-sh-at-startup` keywords do not work with IBus in that config file but the file also explains about "xdg-desktop-autostart" and it works to start ibus. If you setup Niri in a virtual host, need to configure 3D acceleration. [Here](#3d-accel) is the configuration of virt-manager(qemu).

    % sudo dnf install niri waybar
<br />
    
    % cat ~/.config/niri/config.kdl
    input (
        keyboard (
            xkb (
                layout: "us"
                options: "ctrl:swapcaps,compose:rctrl"
            }
            numlock
        )
    ...
    )
    
    spawn-at-startup "waybar"

    % cat ~/.config/autostart/org.freedesktop.IBus.Panel.Wayland.Gtk3.desktop 
    [Desktop Entry]
    # IBus Wayland is a branding name but not translatable.
    Name=IBus Wayland
    Exec=ibus start --type wayland
    Type=Application
    Icon=ibus
    NoDisplay=true
    X-Desktop-File-Install-Version=0.27
    OnlyShowIn=niri

***


<h3 id="3d-accel">Configuration 3D acceleration with Virt Manager(QEMU)</h3>

1. Click "View" -> "Detail" menu item
1. Select "Display Spice" item
1. Choose "Spice server" in Type
1. Change "Address" to "None" in Listen Type
1. Enable "Open GL" check button
1. Change "automation" to your rendering hardware
1. Select "Video Virtio" item
1. Choose "Virtio" in Model
1. Enable "3D acceleration" check button
1. Click "Apply" button
1. Click "View" -> "Console" menu item
1. Click "Virtual Machine" -> "Run" menu item
