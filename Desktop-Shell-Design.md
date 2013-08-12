This is an initial discussion around the design of the Desktop Shell, the first of many modules for the Green Island Wayland compositor.

## Participants

Rodolfo Panerai (design lead), [Pier Luigi Fiorini](https://github.com/plfiorini) (development lead and design), Giuseppe Imperato (design).

## Status

 {o} Needs design

 {*} Design in progress

 {o} Needs implementation

 {o} Implementation in progress

 {o} Stable

## Objectives

We strongly believe that the design of a desktop enviroment should be derived from a coherent set of paradigms which constitute the logical structure of the desktop experience. Every developer should be aware of the ideas behind the design of the desktop and should be guided by them in further design choices.

We want to target the following users:

 * The desktop should be easy to use for novices.
 * This simplicity should not discourage in any way elaborated workﬂows for skilled users.

and the following devices:

 * Every device with a mouse (or a trackpad) and a keyboard: desktop PCs and laptops.
 * The technology behind the Hawaii Desktop could be used to create a new interface for touchscreen devices, but mouse and touchscreen require completely diﬀerent UIs: targeting both would end up in a suboptimal solution in both cases (i.e. GNOME 3).

We want our desktop to be:

 * **Simple:**
  * easy to explore and lightweight;
  * avoid the trend to include complex frameworks for uneeded automations, data management and interoperation between applications:
 * **Intuitive:**
  * do not break well established workﬂows just for the sake of originality;
  * users should not ponderate too much their actions;
 * **Coherent:**
  * consistent behavior across components;
  * consistent look across components;

## Discussion

Oxygen window theme and Faenza icon theme are used in these mockups.

[[Desktop-Shell-Design-desktop.png|frame|alt=Launcher with two windows and a wallpaper|align=center]]

A desktop shell is, ﬁrst of all, a place to display and manage application windows.
To make our desktop nicer, we add a background image: a wallpaper. By default the desktop do not display the content of a folder.
Then we need a launcher to launch applications and manage their windows (minimize, restore, set focus).

[[Desktop-Shell-Design-launcher-panel-elements.png|frame|alt=Elements of the launcher|align=center]]

The launcher is placed on the the bottom of the screen and is always completely extended to its maximum lenght.
It has:

 1. an icon to display an application menu;
 1. icons to activate the exposé eﬀect and to minimize all windows;
 1. left aligned application icons for launchers and tasks;

_The exact behavior for a left click on tasks is still to be discussed._

The content of the launcher varies in accordance to the active virtual desktop.

An option is provided to manage single windows instead of application icons:

[[Desktop-Shell-Design-launcher-panel-single-windows.png|frame|alt=Launcher showing all the windows|align=center]]

For all controls and informations handled by the desktop shell itself and not by an application, we have a panel.

[[Desktop-Shell-Design-panel.png|frame|Panel|align=center]]

It's placed on the top of the screen and is always completely extended to its maximum lenght. It has:

 1. (empty space in ﬁgure) an icon for activating a virtual-desktop-manager mode (to be discussed);
 1. controls to select the workspace;
 1. (empty space in ﬁgure) left aligned icons for desktop tools (see next slides, to be discussed);
 1. a clock and calendar;
 1. a right aligned system tray;
 1. a user account menu;
 1. an icon for the shutdown menu;
 1. an icon for notiﬁcations;

We propose two ideas for desktop menus:

[[Desktop-Shell-Design-menus.png|frame|alt=Desktop menus|align=center]]

The application menu uses all the space available, there is no point in having to navigate through a small menu.

[[Desktop-Shell-Design-appschooser.png|frame|alt=Applications chooser|align=center]]

Notiﬁcations appear on the top right. Notiﬁcations are intended as passive information containers, no interactivity of any kink is provided.

[[Desktop-Shell-Design-notifications.png|frame|alt=Notifications|align=center]]

An alternative to desktop widget is proposed for common tasks. Here is an example of a one-key-stroke-launch desktop terminal.

[[Desktop-Shell-Design-desktop-tools.png|frame|alt=Desktop tools, terminal||align=center]]

## Goals and scope

We want to try to maintain as much as possible a uniform look between window widgets and desktop shell widgets.
Desktop and window themes shold be thought as a whole.

In our example desktop elements use the same palette as the oxygen window theme (same tone of grey, same light cyan for selected controls).

## Concepts

Some mockups from Giuseppe Imperato for AppChooser, some indicators and the notification area:

[[Desktop-Shell-Design-AppChooser.jpg]]

[[Desktop-Shell-Design-Clock1.png|frame|alt=Clock #1]]
[[Desktop-Shell-Design-Clock2.png|frame|alt=Clock #2]]

[[Desktop-Shell-Design-User1.png|frame|alt=User #1]]
[[Desktop-Shell-Design-User2.png|frame|alt=User #2]]

[[Desktop-Shell-Design-NotificationArea1.png|frame|alt=Notification area #1]]
[[Desktop-Shell-Design-NotificationArea2.png|frame|alt=Notification area #2]]

## Guidelines

_Design guidance for developers._

## Comments

_Other relevant comments._