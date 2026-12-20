# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Maxime Gauduin <archlinux.org>

pkgname=libretro-snes9x
pkgver=20261213.203041.gaf870e0e46e0
pkgrel=1
epoch=1
pkgdesc='Super Nintendo Entertainment System core'
arch=(x86_64)
url=https://github.com/libretro/snes9x
license=(
  GPL-2.0-or-later
  LGPL-2.1-only
  LicenseRef-custom
)
groups=(libretro)
depends=(
  glibc
  libretro-core-info
  libstdc++
  zlib
)
makedepends=(git)
source=(libretro-snes9x::git+https://github.com/libretro/snes9x.git#commit=${pkgver##*.g})
b2sums=('b1e54e7d36382302e3d39f09f74e9d98f493bbd68cbc1e6f1417ae85a92551c591210385901204707cd4af90cf9d5c567e44932e201f18d9d7974bcbea95a047')

build() {
  make -C libretro-snes9x/libretro
}

package() {
  install -Dm 644 libretro-snes9x/libretro/snes9x_libretro.so -t "${pkgdir}"/usr/lib/libretro/
  install -Dm 644 libretro-snes9x/LICENSE -t "${pkgdir}"/usr/share/licenses/libretro-snes9x/
}
