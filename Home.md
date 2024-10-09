# Post-install hints & tips

Enlightenment's most useful **key bindings**:

* Alt+Escape to launch Everything

* Alt+Tab to switch between windows on the same desktop

* Ctrl+Alt+End to restart Enlightenment

Run **enlightenment_remote -help** in a terminal to display E's hidden commands (enabling “DBus Extension” in Module Settings -> System is a plus).

Useful **edge bindings**:

 * Settings Panel -> Input -> Edge Bindings (Settings) -> “Add” and select the left vertical edge of the miniature view, then “Apply”

 * Scroll down the Action pannel and click on “Flip Desktop Left”, then “Apply”

 * Add another binding (select the right vertical edge) to flip desktop right

**Localized** (Main) Applications menu: Settings P. -> Menus -> Menu Settings -> Applications -> Lxde (Applications) or select Xfce (Applications) on Xubuntu, Kf5 (Applications) on Kubuntu, then restart Enlightenment

Settings P. -> Preferences -> Elementary Config -> More -> **Rendering** -> select OpenGL/OpenGL-ES then restart Enlightenment

Settings P. -> Apps -> **Startup Applications** -> System -> and tick “Network” then launch Everything and type/select nm-applet to add it to the systray

Advanced users may also need to autostart additional services like:
1. Certificate and Key Storage 
2. Secret Storage Service
3. SSH Key Agent

Look and feel of **Qt applications**:

* Install qt5ct, qt5-style-plugins and libcanberra-gtk-module

* Run Qt5 Settings then select “gtk2” in Appearance -> Style

* Settings P. -> Advanced -> Environment variables: Add _QT_STYLE_OVERRIDE_ in the first box and _qt5ct_ in the next one

* Settings P. -> Advanced -> Environment variables: Also add _QT_QPA_PLATFORMTHEME_ in the first box and _qt5ct_ in the next one

Preferred **fonts**: Settings P. -> Look -> Fonts -> Fonts Settings -> Noto Sans

Preferred **theme**: Settings P. -> Look -> GTK Applications -> Arc-Dark

Preferred **icons**: Settings P. -> Look -> Icons -> Papirus-Dark

Settings P. -> Look -> Compositor -> Composite Settings -> General and tick “**Don't fade backlight**”

_Extra_ | Other cool icons: https://gitlab.com/kalilinux/packages/kali-themes/-/tree/kali/master/share/icons (Flat-Remix-Blue-Dark)

_Extra_ | Another cool gtk theme: https://gitlab.com/kalilinux/packages/kali-themes/-/tree/kali/master/share/themes (Kali-Dark)

_Extra_ | Awesome fonts for Terminology and coding tasks: sudo apt install [fonts-firacode](https://github.com/tonsky/FiraCode)

**Xephyr** can be useful for testing and debugging purposes, or simply to access Enlightenment if you're not able to do it otherwise.
To use xephyr, open a terminal and cd to your enlightenment source folder. Two little scripts are available: Just run **./x-ui.sh** or **./xdebug.sh**.