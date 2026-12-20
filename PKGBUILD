# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Duck Hunt <vaporeon@tfwno.gf>

pkgname=libretro-mgba
pkgver=20261208.102528.g0756cfb071bf
pkgrel=1
pkgdesc='Nintendo Game Boy Advance core'
arch=(x86_64)
url=https://github.com/libretro/mgba
license=(MPL-2.0)
groups=(libretro)
depends=(
  glibc
  libretro-core-info
)
makedepends=(
  cmake
  git
  ninja
)
source=(libretro-mgba::git+https://github.com/libretro/mgba.git#commit=${pkgver##*.g})
b2sums=('5c5140a547ebe9316e06afced30320934f2c42f164aa21b15db03db9299d173f5c71264f2909b73779ece792210370f9ad5a7d0a5db10780f50be6a6a72ab83d')

build() {
  cmake -S libretro-mgba -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=None \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DBUILD_LIBRETRO=ON \
    -DLIBMGBA_ONLY=ON
  cmake --build build
}

package() {
  install -Dm 644 build/mgba_libretro.so -t "${pkgdir}"/usr/lib/libretro/
}
