# Maintainer: Balló György <ballogyor+arch at gmail dot com>

pkgname=xviewer
pkgver=3.4.21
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
b2sums=(4b0e8a019b028af48576eac9b2ec61041665fb6412adc9a5473a06d38b1237397133d46f81c626c8e78dce5c31c67163215f9d2001ac2aedd6a2522dfe5b1c22)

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
