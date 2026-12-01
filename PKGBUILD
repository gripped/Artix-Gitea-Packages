# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=pegtl3
pkgver=3.2.9
_commit=d59d07a84cd437e2047c8303387c274587698aa9
pkgrel=1
pkgdesc='Parsing Expression Grammar Template Library (v3)'
arch=(any)
url='https://github.com/taocpp/PEGTL'
license=(BSL-1.0)
makedepends=(
  cmake
  git
)
conflicts=(
  pegtl
)
source=(
  "pegtl::git+$url#commit=$_commit?signed"
)
b2sums=('fdee5618b5c60d477755c1eb6415504d815ddc732eed53ef044e8fefacb1cf300dee0cdf6833c8f2c5b682c34cd81ad6450c2c433ae8620c2ac4a8f906d75e85')
validpgpkeys=(
  '3AC06334B62566C11A5912FB014C496DEC39EB21' # Daniel Frey <d.frey@gmx.de>
  '7FC5CCB763BC7C9141E834CCA8B7BB79E2DC1F33' # Dr. Colin Hirsch <github@colin-hirsch.net>
)

pkgver() {
  cd pegtl
  git describe --tags
}

build() {
  cmake -B build -S pegtl \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -Wno-dev \
    -DPEGTL_INSTALL_DOC_DIR=share/doc/$pkgname \
    -DPEGTL_INSTALL_CMAKE_DIR=lib/cmake/pegtl \
    -DPEGTL_BUILD_EXAMPLES=OFF \
    -DPEGTL_BUILD_TESTS=ON
  cmake --build build
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="$pkgdir" cmake --install build --prefix=/usr
  cd pegtl
  install -vDm 644 -t "$pkgdir/usr/share/doc/$pkgname" README.md
}
