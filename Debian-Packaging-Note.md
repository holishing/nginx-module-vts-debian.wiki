
## Hello sbuild!

```bash
sudo apt install sbuild-debian-developer-setup
sudo sbuild-debian-developer-setup
newgrp sbuild
#logout login
sbuild -d unstable hello
sudo sbuild-debian-developer-setup --suite=bookworm
sbuild -d bookworm hello
```

## Let sbuild use tmpfs / RAMdisk (Optional)

```fstab
# For speeding up sbuild/schroot and prevent SSD wear-out
none /var/lib/schroot/session        tmpfs uid=root,gid=root,mode=0755 0 0
none /var/lib/schroot/union/overlay  tmpfs uid=root,gid=root,mode=0755 0 0
none /var/lib/sbuild/build           tmpfs uid=sbuild,gid=sbuild,mode=2770 0 0
```

## get git source for debian packaging
- If someone already packaged it: `debcheckout`
- ... not yet: just `git clone` your target repo!

## struggling with `debian/` format
- copy someone's packaging script
  - It's better to license it clearly, If you want to make it public.
- [Learn](https://www.debian.org/doc/manuals/packaging-tutorial/packaging-tutorial.zh_TW.pdf)
- Learn how to use `dch`

## use gbp to import source tarball

get the source tarball on your own at first time

```bash
sudo apt install git-buildpackage
gbp import-orig --no-sign-tags ../v0.2.2.tar.gz
```

## Build it!
```bash=
sbuild -d unstable
sbuild -d bookworm ## any distro you want to backport
```

## Use lintian to fix package format

TBD ~~IDN~~

## Deliver your built package

TBD

## DemoDemo
- <https://github.com/holishing/nginx-module-vts-debian>

- ref: <https://wiki.debian.org/sbuild>