# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>

pkgbase=libretro-beetle-psx
pkgname=(
  libretro-beetle-psx
  libretro-beetle-psx-hw
)
pkgver=20261215.162908.gc68abaddad18
pkgrel=1
pkgdesc='Sony PlayStation core'
arch=(x86_64)
url=https://github.com/libretro/beetle-psx-libretro
license=(GPL-2.0-only)
groups=(libretro)
depends=(
  libgcc
  libretro-core-info
  libstdc++
  zlib
)
makedepends=(
  git
  libglvnd
  mesa
  vulkan-icd-loader
)
source=(libretro-beetle-psx::git+https://github.com/libretro/beetle-psx-libretro.git#commit=${pkgver##*.g})
b2sums=('d6f51435fddc4aa5be6b8460fe40ea8801da4fb608d760a04d6fc8b2baf67f6ad846fb54b789e8081832b4e0506d2a3182293b544a70a65d2b3ae085c2d11d3e')

prepare() {
  cp -r libretro-beetle-psx{,-hw}
}

build() {
  make \
    HAVE_LIGHTREC=1 \
    SYSTEM_LIBCHDR=0 \
    SYSTEM_ZLIB=1 \
    -C libretro-beetle-psx
  make \
    HAVE_HW=1 \
    HAVE_LIGHTREC=1 \
    SYSTEM_LIBCHDR=0 \
    SYSTEM_ZLIB=1 \
    -C libretro-beetle-psx-hw
}

package_libretro-beetle-psx() {
  install -Dm 644 libretro-beetle-psx/mednafen_psx_libretro.so -t "${pkgdir}"/usr/lib/libretro/
}

package_libretro-beetle-psx-hw() {
  depends+=(libgl)

  install -Dm 644 libretro-beetle-psx-hw/mednafen_psx_hw_libretro.so -t "${pkgdir}"/usr/lib/libretro/
}

# vim: ts=2 sw=2 et:
