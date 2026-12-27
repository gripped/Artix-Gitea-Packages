# Maintainer: Antonio Rojas <arojas@archlinux.org>

pkgname=libxisf
pkgver=0.2.18
pkgrel=1
pkgdesc='Library to load and write XISF format from PixInsight'
url='https://gitea.nouspiro.space/nou/libXISF'
license=(GPL-3.0-only)
arch=(x86_64)
depends=(
  glibc
  libgcc
  libstdc++
  lz4
  pugixml
  zlib
  zstd
)
makedepends=(
  cmake
  git
)
source=(
  git+https://gitea.nouspiro.space/nou/libXISF#tag=v$pkgver
)
sha256sums=('c8b5ee070ab37045a679f20dab9fe3f1791bb761c5357dfa4b83bae8380d09d9')

build() {
  cmake -B build -S libXISF \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DUSE_BUNDLED_LIBS=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
