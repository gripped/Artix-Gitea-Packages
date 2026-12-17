# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor:
# Contributor: Filipe Laíns (FFY00) <lains@archlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=jxrlib
pkgver=1.4.9
pkgrel=1
pkgdesc="Open source implementation of jpegxr"
arch=('x86_64')
url='https://github.com/mircomir/jxrlib'
license=(BSD-2-Clause)
depends=(glibc)
makedepends=(cmake
             git)
source=(git+https://github.com/mircomir/jxrlib#tag=$pkgver)
sha256sums=('0cd7172f38d63638becdcfae09ff9c86bd522c460a9a31afdf513d3aa8f9d0ef')

prepare() {
  cd $pkgname
  sed -e "s|^CC=cc|CC=cc $CFLAGS $LDFLAGS|" -i Makefile # Use system build flags
}

build() {
  cd $pkgname
  make SHARED=1 DIR_INSTALL=/usr
}

package() {
  cd $pkgname
  make SHARED=1 DIR_INSTALL="$pkgdir/usr" install
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
# Fix install dir in pc file
  sed -e 's|/build/jxrlib/pkg/jxrlib||' -i "$pkgdir"/usr/lib/pkgconfig/libjxr.pc
}
