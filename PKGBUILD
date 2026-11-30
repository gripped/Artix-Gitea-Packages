# Maintainer: Balló György <ballogyor+arch at gmail dot com>

pkgname=xviewer
pkgver=3.4.20
pkgrel=1
pkgdesc='Simple image viewer'
arch=(x86_64)
url='https://github.com/linuxmint/xviewer'
license=(GPL-2.0-or-later)
groups=(x-apps)
depends=(
  at-spi2-core
  cairo
  cinnamon-desktop
  dconf
  exempi
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  lcms2
  libexif
  libjpeg-turbo
  libpeas
  librsvg
  libx11
  xapp
  zlib
)
makedepends=(
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  itstool
  meson
)
optdepends=('xviewer-plugins: Additional features')
source=("git+https://github.com/linuxmint/xviewer.git#tag=$pkgver")
b2sums=(feff38c62fe233003558ff7dfa5f3d14ef4cf92eac1daa17b49c8f60d279fba79832cc37c0e62d536b88443238f0a2e9afc2032d1690d597e4a083d35cc94906)

prepare() {
  cd $pkgname
}

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}
