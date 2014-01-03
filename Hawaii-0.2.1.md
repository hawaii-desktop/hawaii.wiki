This is Hawaii feature plan and notes about this release.

The plan is to release improvements and some new features.

This version will require Qt 5.2.x.

Since Wayland/Weston 1.4 will be released before Hawaii we need to add compatibility to it and remove compatibility with Weston 1.2. Whether we'll be compatible with Weston 1.3 is not decided yet.

## Features

## Screen saver

Create a simple screen saver application and implement the wl_screensaver interface on both the Weston plugin and the QML compositor.

**Modules:** hawaii-shell

**Issues:**
 * https://github.com/mauios/hawaii-shell/issues/117

## Animated wallpapers

Complete support for animated wallpapers.

**Modules:** hawaii-shell, hawaii-wallpapers

**Issues:**
 * https://github.com/mauios/hawaii-wallpapers/issues/4

## Translations for Hawaii Shell

Enable translations in Hawaii Shell.

**Modules:** hawaii-shell

**Issues:**
 * https://github.com/mauios/hawaii-shell/issues/121

## Various shell improvements

Small improvements to Hawaii Shell.

**Modules:** hawaii-shell

**Issues:**
 * https://github.com/mauios/hawaii-shell/issues/112
 * https://github.com/mauios/hawaii-shell/issues/113
 * https://github.com/mauios/hawaii-shell/issues/119
 * https://github.com/mauios/hawaii-shell/issues/120