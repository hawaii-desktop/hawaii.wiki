This is Hawaii feature plan and notes about this release.

Hawaii 0.2.0 is the first stable release.

The plan is to release a desktop with the most important features available so that people can start using it. More features such as power management will be available later.

This release requires Qt 5.2 from git and the qtwayland (stable branch).
Patches on top of qtwayland are not required anymore.

## Features

### Shell

Done:

* Launcher with AppChooser
* Panel
* Multi-screen fixes for shell windows
* Notification bubbles
* PolicyKit agent
* Lock screen without password request
* Settings with changes notifications
* Weston plugin written in C++ with Exposé-like effect and windows animations

To do:

* Fix how the Launcher respond to changes notifications
* Simple task bar
* Notifications panel

### System Preferences

Done:

* Background preflet with the ability to select system wallpapers and colors.
* Desktop preflet with Launcher settings

To do:

* Network preflet

### Icon themes

To do:

* Update symbolic icons

### Widget styles

Done:

* Initial "Minimalist" style for QtQuick Controls