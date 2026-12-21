# Maintainer: Alexander Epaneshnikov <alex19ep@archlinux.org>
# Contributor: Brad Fanella <cesura@archlinux.org>
# Contributor: Martin Wimpress <code@flexion.org>

pkgname=mate-desktop
pkgver=1.28.3
pkgrel=1
pkgdesc="Library with common API for various MATE modules"
arch=(x86_64)
url='https://github.com/mate-desktop/mate-desktop'
license=('GPL-2.0-or-later AND LGPL-2.0-or-later')
depends=(
  at-spi2-core
  cairo
  dconf
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  iso-codes
  libgcc
  libx11
  libxrandr
  startup-notification
)
makedepends=(
  git
  gobject-introspection
  gtk-doc
  mate-common
)
groups=(mate)
source=("git+https://github.com/mate-desktop/mate-desktop.git#tag=v$pkgver")
b2sums=(e2b4fb31fa246ee4279a0e8442cf906a2c5c29d5a56281daf804daa4643fec929f517df4536a22b83def8486f672c05294971fe98d54ed78bf1d25631ae9c2dd)

prepare() {
  cd $pkgname
  autoreconf -fiv
}

build() {
  cd $pkgname
  ./configure \
    --prefix=/usr \
    --sysconfdir=/etc \
    --localstatedir=/var \
    --enable-gtk-doc
  make
}

package() {
  cd $pkgname
  make DESTDIR="$pkgdir" install
}
