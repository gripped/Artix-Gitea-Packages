# Maintainer: David Runge <dvzrv@archlinux.org>

_name=cmocka
pkgname=lib32-cmocka
pkgver=2.0.4
pkgrel=1
pkgdesc='Elegant unit testing framework for C with support for mock objects'
url='https://cmocka.org/'
arch=(x86_64)
license=(Apache-2.0)
depends=(
  cmocka
  lib32-glibc
)
makedepends=(cmake)
provides=(libcmocka.so)
options=(!lto)
source=(https://cmocka.org/files/2.0/$_name-$pkgver.tar.xz{,.asc})
sha512sums=('41aa9be402886145488c0dcb5465d3c0210c60a231a63bd8123e67c0aea5cb8a1a55e0fcb54f6337e6ca588b694387cd0e76996d6d9d559294b380494c7188da'
            'SKIP')
b2sums=('301be00528372915f6e09e3a53afc8351980b1f53000f698e58fede68cb87a2864d3e573a6ee764dd592a33603fe6fa8c729912dd7ff442adc5e3dcedbf3d3b4'
        'SKIP')
validpgpkeys=('8DFF53E18F2ABC8D8F3C92237EE0FC4DCC014E3D') # Andreas Schneider <asn@cryptomilk.org>

build() {
  local cmake_options=(
    -B build
    -D CMAKE_BUILD_TYPE=Release
    -D CMAKE_INSTALL_LIBDIR=lib32
    -D CMAKE_INSTALL_PREFIX=/usr
    -D UNIT_TESTING=ON
    -S $_name-$pkgver
    -W no-dev
  )

  export CC='gcc -m32'
  export PKG_CONFIG_PATH='/usr/lib32/pkgconfig'

  cmake "${cmake_options[@]}"
  cmake --build build --verbose
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  rm -rvf "$pkgdir/usr/include"
}
# vim: ts=2 sw=2 et:
