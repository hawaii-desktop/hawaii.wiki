## Details

Usually a Linux system boot process looks like this:

```
  BIOS
  bootloader
  kernel
  initramfs (dracut)
  mount root filesystem on /sysroot
  move /sysroot to /
  exec /sbin/init
```

Maui uses [OSTree](http://live.gnome.org/OSTree) and the boot process looks like this:

```
  BIOS
  bootloader
  kernel
  initramfs (dracut)
  mount root filesystem on /sysroot
  move /sysroot to /
  parse ostree=foo argument from kernel command line
  make a readonly bind mount over /ostree/foo
  bind mount /ostree/foo/var to /ostree/var
  bind mount /ostree/foo/home to /home
  chroot(/ostree/foo)
  exec /sbin/init
```

## Bind mount layout

### /home

Home directories are shared among the operating systems managed by OSTree, this implies that we share uid/gid mappings.

### /var

We don't share /var; that would create a lot of potential sources of conflict.  In practice, all operating systems one boots with OSTree must not outright fail when presented with contents of /var they don't expect.  Ideally in fact, all data stored there that's parsed should be both forwards and backwards compatible.

### /etc

At the moment, /etc is stored in OSTree.

### /usr

Everything else is considered part of the operating system, and has a read-only bind mount over it.  We might later poke a hole through this for /usr/local (which would point to /ostree/local).