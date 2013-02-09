## Introduction

This little document contains instructions on how to perform the most common tasks.

We assume that you have already built a system image following [this guide](How-to-build-an-image), this means that most of the time paths in the following examples were previously seen in the guide (for example we assume that you created ~/git and cloned the manifest repository there).

## Fetch a new version of specific components

If you want to fetch a new version of some specific components use the ```ostbuild resolve``` command.
For example if you want to fetch all the Qt modules:

```sh
ostbuild resolve --manifest=~/git/maui/manifest.json --fetch qtbase qtjsbackend qtxmlpatterns qtdeclarative qtjsondb qtgraphicaleffects qtimageformats qtmultimedia qtsvg qttools qtpim qt3d qtconnectivity qtlocation qtsensors qtwayland qtscript qtquick1 qt-creator
```

A subsequent ```ostbuild build``` will just build these components because they are the only one that have changed since the previous ```ostbuild resolve```.

## Patch a component

First checkout the source code from the git mirror that ```ostbuild resolve --fetch``` made. This will automatically apply all the patches.

Assuming you want to patch qtbase just do:

```sh
ostbuild checkout --checkoutdir mycheckout qtbase
```

Now enter the _mycheckout_ directory, make your changes and ```git commit``` your work every time you need it.

With the command below, every local commit you made will turn into a patch:

```sh
git format-patch -1 -s --subject-prefix='PATCH][BUILD'
```

Patch names will be in this format: <NUMBER>-<SUMMARY>.patch, where <NUMBER> is an incremental number and <SUMMARY> is the first line of the commit message.

Now copy the patches to ~/git/maui/patches, rename them prepending the _qtbase_ name (see how the other patches are named), ```git add``` them, and add them to the manifest file in the _qtbase_ patches entry.

More on how to create and apply patches with git [here](https://ariejan.net/2009/10/26/how-to-create-and-apply-a-patch-with-git).