# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Lauri Niskanen <ape@ape3000.com>

pkgname=libretro-gambatte
pkgver=20261215.011324.gc29be25df4e6
pkgrel=1
pkgdesc='Nintendo Game Boy/Game Boy Color core'
arch=(x86_64)
url=https://github.com/libretro/gambatte-libretro
license=(GPL-2.0-only)
groups=(libretro)
depends=(
  glibc
  libretro-core-info
  libstdc++
)
makedepends=(git)
source=(libretro-gambatte::git+https://github.com/libretro/gambatte-libretro.git#commit=${pkgver##*.g})
b2sums=('85afeef3bfa64e0f7ba8641ac6bf5174e74004b1db7faa7b866e76b050f49a1bf06a6502be10c33a63985a1de36c2894830aa53252f48f3796592d613de31579')

build() {
  make -C libretro-gambatte -f Makefile.libretro
}

package() {
  install -Dm 644 libretro-gambatte/gambatte_libretro.so -t "${pkgdir}"/usr/lib/libretro/
}
