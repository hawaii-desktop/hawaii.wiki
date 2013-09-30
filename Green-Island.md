Green Island extends the QtCompositor API and provides QtQuick components to make Wayland compositors with Qt and QtQuick.

Unfortunately the QtCompositor library is not yet ready to make a compositor that can be used day to day.
The long term plan is to use Green Island to build the Wayland compositor for Hawaii, but until it is ready we made a C++ plugin for Weston available.

Green Island won't probably be able to replace the Weston plugin until Hawaii 0.5.

Here's a table of features that are available from either Weston or our plugin and the corresponding status in the qtwayland and greenisland modules.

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

|                | weston | xwayland.so | cms-colord.so | hawaii-desktop.so | qtwayland | greenisland | hawaii-shell |
|:---------------|:------:|:-----------:|:-------------:|:-----------------:|:---------:|:-----------:|:------------:|
| Compositing    | X      |             |               |                   | X         |             |              |
| X11            |        | X           |               |                   | -         |             |              |
| Color Profiles |        |             | X             |                   | ?         |             |              |
| Protocols      |        |             |               | X                 |           |             | -            |
| Layers         | X      |             |               | X                 |           | -           | -            |
| Workspaces     |        |             |               | X                 |           |             | -            |
| Screenshot     | X      |             |               |                   |           | -           | -            |
| Screencast     | X      |             |               |                   |           | -           | -            |
| Zoom           | X      |             |               | X                 | -         |             | -            |
| Backlight      | X      |             |               | X                 | -         |             |              |
| Sleep/Wake     | X      |             |               | X                 | -         |             |              |
