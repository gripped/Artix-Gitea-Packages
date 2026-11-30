# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>
# Contributor: Steve Holmes <steve.holmes88@gmail.com>
# Contributor: Giulio Bai <giulio@hewle.com>

pkgname=accerciser
pkgver=3.50.0
pkgrel=1
pkgdesc="Interactive Python accessibility explorer for the GNOME desktop"
url="https://gitlab.gnome.org/GNOME/accerciser"
arch=(any)
license=(BSD-3-Clause)
depends=(
  at-spi2-core
  dconf
  gdk-pixbuf2
  glib2
  gtk3
  hicolor-icon-theme
  ipython
  librsvg
  libwnck3
  pango
  python
  python-atspi
  python-cairo
  python-dbus
  python-gobject
  python-packaging
  python-traitlets
  python-xdg
)
makedepends=(
  appstream
  git
  meson
  python-setuptools
  yelp-tools
)
source=("git+https://gitlab.gnome.org/GNOME/accerciser.git#tag=$pkgver")
b2sums=('017623447356a4ab4e98063e4fa84d2bf327810770af292ff9cce378470b782316591b18a69c098559592e84389e5247ae6dfbda6fbe070c198c3155966e7c51')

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
  install -Dt "$pkgdir/usr/share/licenses/$pkgname" -m644 $pkgname/COPYING
}

# vim:set sw=2 sts=-1 et:
