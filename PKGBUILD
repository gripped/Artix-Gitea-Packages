# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor:
# Contributor: Filipe Laíns (FFY00) <lains@archlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=jxrlib
pkgver=1.4.8
pkgrel=1
pkgdesc="Open source implementation of jpegxr"
arch=('x86_64')
url='https://github.com/mircomir/jxrlib'
license=(BSD-2-Clause)
depends=(glibc)
makedepends=(cmake
             git)
source=(git+https://github.com/mircomir/jxrlib#tag=$pkgver)
sha256sums=('82b4678d12b386e625e670343c750d6c142797a598b6dca5cd9d4382e97d602d')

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
