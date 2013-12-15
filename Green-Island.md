Green Island extends the QtCompositor API and provides QtQuick components to make Wayland compositors with Qt and QtQuick.

Unfortunately the QtCompositor library is not yet ready to make a compositor that can be used day to day.
The long term plan is to use Green Island to build the Wayland compositor for Hawaii, but until it is ready we make a [C++ plugin](https://github.com/hawaii-desktop/shell/tree/master/src/weston) for Weston available.

The Hawaii compositor made using Green Island is [here](https://github.com/hawaii-desktop/shell/tree/master/src/compositor).

Green Island won't probably be able to replace the Weston plugin until Hawaii 0.5.
There are many tasks to do at different levels of the stack (QtCompositor, Green Island or the Hawaii compositor).

We cannot switch from Weston to the Hawaii compositor until all features are provided.
A very important feature currently missing is XWayland compatibility and that will probably be achieved upstream on the qtwayland module.

Here's a table of features that are available on either Weston or our plugin and the corresponding status in the qtwayland, greenisland and hawaii-shell modules.

Legend:

|   | Explaination                                    |
|---|:------------------------------------------------|
| X | Implemented                                     |
| - | Yet to be done                                  |
| ? | To be done, but unsure this is the right module |
| + | Partially implemented                           |

Modules:

| Module                | Description                |
|:----------------------|:---------------------------|
| **weston**            | Weston compositor          |
| **xwayland.so**       | XWayland plugin for Weston |
| **cms-colord.so**     | colord plugin for Weston   |
| **hawaii-desktop.so** | Hawaii plugin for Weston   |
| **qtwayland**         | qtwayland module           |
| **greenisland**       | greenisland module         |
| **hawaii-shell**      | Hawaii compositor          |

Features:

|                           | weston | xwayland.so | cms-colord.so | hawaii-desktop.so | qtwayland | greenisland | hawaii-shell |
|:--------------------------|:------:|:-----------:|:-------------:|:-----------------:|:---------:|:-----------:|:------------:|
| **Compositing**           | X      |             |               |                   | X         |             |              |
| **Idle and inhibit**      | X      |             |               |                   |           | X           |              |
| **X11**                   |        | X           |               |                   | -         |             |              |
| **Color Profiles**        |        |             | X             |                   | ?         |             |              |
| **Layers**                | X      |             |               | X                 |           | -           | -            |
| **Protocols**             |        |             |               | X                 |           |             | -            |
| _hawaii.xml_              |        |             |               | X                 |           |             | +            |
| -> _Surface roles_        |        |             |               | X                 |           |             | +            |
| -> _Custom position_      |        |             |               | X                 |           |             | X            |
| -> _Available geometry_   |        |             |               | X                 |           |             | -            |
| -> _Key bindings_         |        |             |               | X                 |           |             | X            |
| -> _Window tracking_      |        |             |               | X                 |           |             | X            |
| -> _Popups_               |        |             |               | X                 |           |             | X            |
| -> _Modal dialogs_        |        |             |               | X                 |           |             | -            |
| -> _Minimize and restore_ |        |             |               | X                 |           |             | -            |
| -> _Workspaces_           |        |             |               | X                 |           |             | -            |
| -> _Element grabbing_     |        |             |               | X                 |           |             | X            |
| -> _Grab cursor_          |        |             |               | X                 |           |             | -            |
| -> _Lock screen_          |        |             |               | X                 |           |             | X            |
| -> _Windows switching_    |        |             |               | X                 |           |             | -            |
| _input-method.xml_        |        |             |               | +                 | [X](https://codereview.qt-project.org/#change,69974)     |             | -            |
| _text.xml_                |        |             |               | +                 | [X](https://codereview.qt-project.org/#change,69974)     |             | -            |
| _notification-daemon.xml_ |        |             |               | X                 |           |             | -            |
| _screensaver.xml_         |        |             |               | X                 |           |             | -            |
| **Effects**               |        |             |               | X                 |           |             | -            |
| _MapSurface_              |        |             |               | X                 |           | X           |              |
| _UnmapSurface_            |        |             |               | X                 |           | X           |              |
| _FadeMoving_              |        |             |               | X                 |           |             | -            |
| _GridDesktops_            |        |             |               | X                 |           |             | -            |
| _Minimize_                |        |             |               | X                 |           |             | -            |
| _Opacity_                 |        |             |               | X                 |           |             | -            |
| _Scale_                   |        |             |               | X                 |           |             | -            |
| _Zoom_                    |        |             |               | X                 |           |             | -            |
| **Workspaces**            |        |             |               | X                 |           |             | -            |
| **Screenshot**            | X      |             |               |                   |           | -           | -            |
| **Screencast**            | X      |             |               |                   |           | -           | -            |
| **Zoom**                  | X      |             |               | X                 | -         |             | -            |
| **Backlight**             | X      |             |               | X                 | -         |             |              |
| **Sleep/Wake**            | X      |             |               | X                 | -         |             |              |