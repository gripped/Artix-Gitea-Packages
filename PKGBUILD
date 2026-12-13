# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>
# Contributor: Damir Perisa <damir.perisa@bluewin.ch>

pkgbase=openbabel
pkgname=(openbabel python-openbabel)
pkgver=3.2.1
pkgrel=2
pkgdesc='A library designed to interconvert between many file formats used in molecular modeling and computational chemistry'
arch=(x86_64)
url='https://openbabel.org/'
license=(GPL-2.0-only)
depends=(
  libgcc
  libstdc++
  glibc
)
makedepends=(
  boost
  cmake
  coordgen
  eigen
  git
  inchi
  maeparser
  python-setuptools
  rapidjson
  swig
  wxwidgets-gtk3
)
source=(
  git+https://github.com/openbabel/openbabel#tag=openbabel-${pkgver//./-}
  wxwidgets-3.4.patch
)
sha256sums=('ea037205e22522f87af2dd7f717d3af6511319b778223eb6e39f968309f983a2'
            '637ae0313e76d7180b2b13130cc8dfa504ef79a9d7e3af84023effc43b5b0d64')

prepare() {
  patch -d openbabel -p1 < wxwidgets-3.4.patch
}

build() {
  cmake -B build -S openbabel \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DRUN_SWIG=ON \
    -DPYTHON_BINDINGS=ON \
    -DOPENBABEL_USE_SYSTEM_INCHI=ON
  cmake --build build

  # To split python bindings
  sed -i '/scripts.cmake_install.cmake/d' build/cmake_install.cmake
}

package_openbabel() {
  depends+=(cairo
            coordgen
            inchi
            libxml2
            maeparser
            zlib)
  optdepends=('wxwidgets-gtk3: GUI interface')

  DESTDIR="$pkgdir" cmake --install build
}

package_python-openbabel() {
  depends+=(openbabel
            python)

  DESTDIR="$pkgdir" cmake --install build/scripts
}
