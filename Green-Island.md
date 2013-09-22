Green Island is Hawaii compositor for Wayland.
It is based on the QtCompositor API from qtwayland and loads plugins that implement custom compositors.

QtCompositor is not yet ready for a desktop compositor so a C++ plugin for Weston have been made in order to advance Hawaii development until a proper replacement is in place.

Green Island won't probably be able to replace the Weston plugin until Hawaii 0.5.

Here's a table of features that are available from either Weston or our plugin and the corresponding status in the qtwayland and greenisland modules.

|                       | Compositing | X11 | Protocol |
|:----------------------|:-----------:|:---:|:--------:|
| **weston**            | X           |     |          |
| **xwayland.so**       |             | X   |          |
| **hawaii-desktop.so** |             |     | X        |
| **qtwayland**         | X           | -   |          |
| **greenisland**       |             |     |          |
| **hawaii-shell**      |             |     | -        |