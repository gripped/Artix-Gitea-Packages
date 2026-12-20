# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>

pkgname=libretro-overlays
pkgver=20261212.143215.gf5fab9afc1ac
pkgrel=1
pkgdesc='Collection of overlays for libretro'
arch=(any)
url=https://github.com/libretro/common-overlays
license=(CC-BY-4.0)
groups=(libretro)
depends=(
  bash
  python
  python-pillow
)
makedepends=(git)
source=(libretro-overlays::git+https://github.com/libretro/common-overlays.git#commit=${pkgver##*.g})
b2sums=('303a8598ba5f14fb54a352d331a08d0a67b17644e3bd8dd7fb9b8b1ec6004ed586726ff858997ad37ef461db17c9c84a3518922b6c03c2fadb71e536624f4f51')

package() {
  make DESTDIR="${pkgdir}" install -C libretro-overlays
}
