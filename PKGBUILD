# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor:
# Contributor: Filipe Laíns (FFY00) <lains@archlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=jxrlib
pkgver=1.5.0
pkgrel=1
pkgdesc="Open source implementation of jpegxr"
arch=('x86_64')
url='https://github.com/mircomir/jxrlib'
license=(BSD-2-Clause)
depends=(
  glibc
)
makedepends=(
  cmake
  git
)
source=(
  git+https://github.com/mircomir/jxrlib#tag=$pkgver
)
sha256sums=('39b597bc9e80830dcfc7ccb5a35690e2d9a2cbac82752a22557cae1b650333cb')

prepare() {
  cd $pkgname
#  sed -e "s|^CC=cc|CC=cc $CFLAGS $LDFLAGS|" -i Makefile # Use system build flags
}

build() {
  cmake -B build -S $pkgname \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_BUILD_TYPE=None \
    -DBUILD_SHARED_LIBS=ON
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 $pkgname/LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
