# Maintainer: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Ner0 <darkelfdarkelf666@yahoo.co.uk>

pkgname=granite
pkgver=6.3.0
pkgrel=1
epoch=1
pkgdesc='Library that extends GTK'
arch=(x86_64)
url=https://github.com/elementary/granite
license=(LGPL-3.0-or-later)
groups=(pantheon)
depends=(
  cairo
  gdk-pixbuf2
  glib2
  glibc
  gsettings-desktop-schemas
  gtk3
  hicolor-icon-theme
  libgee
  pango
)
makedepends=(
  git
  gobject-introspection
  meson
  vala
)
provides=(libgranite.so)
source=(git+https://github.com/elementary/granite.git#tag=${pkgver})
b2sums=('5aa3872b9be07fda6731f2c792effd4328b861c28597e49cdf78c04fd958b9a2ebd928606590d3c79e4de1adf3b67078d93d206fb8077474731eede616f7796c')

build() {
  artix-meson granite build
  ninja -C build
}

package() {
  DESTDIR="${pkgdir}" ninja -C build install
}
