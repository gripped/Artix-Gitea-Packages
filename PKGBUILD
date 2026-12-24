# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Nebulosa <nebulosa2007-at-yandex-dot-ru>

pkgname=xwayland-run
pkgver=0.0.6
pkgrel=1
pkgdesc="Small utilities for running Xwayland or Wayland compositors headless"
url="https://gitlab.freedesktop.org/ofourdan/xwayland-run"
arch=(any)
license=(GPL-2.0-or-later)
depends=(
  python
  weston
  xorg-xauth
  xorg-xwayland
)
makedepends=(
  git
  meson
)
optdepends=(
  'cage: Alternative wayland compositor'
  #'gnome-kiosk: Alternative wayland compositor'
  'kwin: Alternative wayland compositor'
  'mutter: Alternative wayland compositor'
)
provides=(
  wlheadless-run
  xwfb-run
)
conflicts=(
  wlheadless-run
  xwfb-run
)
source=("git+$url.git#tag=$pkgver")
b2sums=('02d493339ed99fa11aafc68a9d19ea7231b588609b2a0fc925fd605d4ea13b81e6631d85fc6527addc9492e88471cd996cc3976140d80b3db38f201d759bc50a')

prepare() {
  cd $pkgname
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
