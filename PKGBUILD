# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Maintainer: Jelle van der Waa <jelle@archlinux.org>
# Contributor: Balló György <ballogyor+arch at gmail dot com>
# Contributor: Fabian Bornschein <fabiscafe@archlinux.org>
# Contributor: Stefano Facchini <stefano.facchini@gmail.com>

pkgname=gnome-boxes
pkgver=50.2
pkgrel=1
pkgdesc='Simple GNOME application to access virtual systems'
arch=(x86_64)
url='https://apps.gnome.org/Boxes/'
license=(LGPL-2.0-or-later)
depends=(
  cairo
  cdrtools
  dconf
  edk2-ovmf
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libarchive
  libgcc
  libgudev
  libhandy
  libosinfo
  libportal
  libportal-gtk3
  libsoup3
  libusb
  libvirt-glib
  libxml2
  qemu-desktop
  spice-gtk
  webkit2gtk-4.1
)
makedepends=(
  appstream
  git
  gobject-introspection
  itstool
  meson
  vala
)
groups=(gnome-extra)
source=(
  # GNOME Boxes tags use SSH signatures which makepkg doesn't understand
  "git+https://gitlab.gnome.org/GNOME/gnome-boxes.git#tag=${pkgver/[a-z]/.&}"
  "git+https://gitlab.gnome.org/felipeborges/libovf-glib.git"

  # Fix Ctrl+N shortcut not working
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/614
  0001-app-window-Fix-Ctrl-N-shortcut-not-working.patch
  0002-app-window-VM-assistant-needs-the-media-URL-in-the-n.patch

  # Use fallback dirs when user special dirs don't exist
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/634
  0003-Use-fallback-dirs-when-user-special-dirs-don-t-exist.patch

  # Use GApplication to parse command line options
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/677
  0004-Use-GApplication-to-parse-command-line-options.patch

  # Present existing window on activation
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/678
  0005-Present-existing-window-on-activation.patch

  # Set zoom level based on scale factor
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/684
  0006-Revert-spice-display-Only-downscale-displays.patch
  0007-spice-display-Set-zoom-level-based-on-scale-factor.patch

  # Fix scrolling after reopening a VM
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/718
  0008-Fix-scrolling-after-reopening-a-VM.patch
)
b2sums=('8e427cbee200e1f22761dd528bf342f0bf2ddb1ca114e01960d33399d6d969b354625b8a7bd4011ea59ed43fa3097e92db026585811503d17964c735f1ff6bc9'
        'SKIP'
        'd407a073a960d00cce7cc284e403d12202df4524777ac8442c9f25f4a16c856017e6fd84bb5d4ff3b1fff3a6c3c05db3bb80742b4673af454a109a313fc1ba9a'
        '2a111cbae1df39c2e7b0b729fb5161edd9bbad634d7c20bb707626883fef80ec8540631fdcafddb014fd3edab3de6cd933e8ef16a7cba2aa189af054cd7bd3e0'
        'bf4c8ff54be3f6613522da6584672069c3042d5ff1090250641c519e1a01c9e20b76810f374626110b1d4d95ba0c9cd5866ce5b8417643751507dd0606c5993e'
        '76b285fa76a667ad05435895da04b5d7ae40ccb694ef38fcea2f3ae5d94d8500054bc6027fbb65f3c3f0f403ba0e97b720cd337eef98b27ac400a73691f14485'
        '344c53808c90fe50d10ebd766aff080e9b0bb83b46eef7fdb6107ea4b5878c08d674046660fbb5bdc3c53692f83fe3bf4d7b6cc1eddf677ba8920254e3fdbe36'
        '1ae2e4e1826d9f7fd6da2bb4a2066a33b9bc90a128bdfb69ab2ab3027917802049e212ecd5be886ccc497adce149bc127d5d2d2097db6ef6ec71d8cc83b7c58b'
        '15bbd36bf840cb6f9a627d367b7dbe0e0e77d02269887b5e9250eb22ed19a3812c103dd16f420e9637c5c7c3ad01a8a33ac1efc54ef5f9e0071154ba50298260'
        '60d2d6cfcfaa86ffb7c96d6ca14cd91e00e2c4d8adbad40b534d3d7fcd256926d224d07b76ccccecc3fdb5b902b8ee572a368d212d50753aa5430f8def537d96')

prepare() {
  cd $pkgname

  local src
  for src in "${source[@]}"; do
    src="${src%%::*}"
    src="${src##*/}"
    src="${src%.zst}"
    [[ $src = *.patch ]] || continue
    echo "Applying patch $src..."
    git apply -3 < "../$src"
  done

  git submodule init
  git submodule set-url subprojects/libovf-glib "$srcdir/libovf-glib"
  git -c protocol.file.allow=always -c protocol.allow=never submodule update
}

build() {
  artix-meson $pkgname build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
