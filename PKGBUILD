# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: Anatol Pomozov <anatol.pomozov@gmail.com>

pkgname=cmocka
pkgver=2.0.5
pkgrel=1
pkgdesc='Elegant unit testing framework for C with support for mock objects'
arch=('x86_64')
url='https://cmocka.org/'
license=('Apache-2.0')
depends=('glibc')
makedepends=('cmake')
options=('!lto')
source=("https://cmocka.org/files/${pkgver%.*}/cmocka-${pkgver}.tar.xz"{,.asc})
sha512sums=('adb383eabd89e360c9c7d1521921483312da38ccdbd10a3492ceaa11f38bfb369811a34bc29705e237af4ce0ef0b67bc6f08fb015eb1fe0ae56ad14f33358eae'
            'SKIP')
validpgpkeys=('8DFF53E18F2ABC8D8F3C92237EE0FC4DCC014E3D') # Andreas Schneider <asn@cryptomilk.org>

build() {
  cmake -S ${pkgname}-${pkgver} -B build \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -Wno-dev \
    -DUNIT_TESTING=ON
  cmake --build build
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="${pkgdir}" cmake --install build
}
