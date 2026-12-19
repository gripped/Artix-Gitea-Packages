# Maintainer: Filipe Laíns <lains@archlinux.org>
# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Kyle Keen <keenerd@gmail.com>
# Contributor: Rachel Mant <aur@dragonmux.network>

pkgbase=kicad-library
pkgname=($pkgbase{,-3d})
pkgver=10.0.9
pkgrel=1
pkgdesc='Assorted libraries for KiCad'
arch=(any)
url='http://kicad.org/'
license=(CC-BY-SA-4.0)
makedepends=(git cmake python)
options=(!strip !debug)
source=(
  "git+https://gitlab.com/kicad/libraries/kicad-packages3D.git#tag=$pkgver"
  "git+https://gitlab.com/kicad/libraries/kicad-symbols.git#tag=$pkgver"
  "git+https://gitlab.com/kicad/libraries/kicad-templates.git#tag=$pkgver"
  "git+https://gitlab.com/kicad/libraries/kicad-footprints.git#tag=$pkgver"
)
sha512sums=('85ec875582a2f9fb44d8f8b38d0dfe008382827e64eafaee4c4e0ffb4021d74e504b408a9cb68c9f8656fde9c3878baf7be5f62b66980be21d3489ef6d48e744'
            '5f31b35c98a693951da0d70aa6ab8b813efc7cf6fc59ca587ced1c08932dd0a3e277f153786f73f674953707b48ffa0e177da2f177328e0565e7823be5885036'
            '46b8685d7104decb21569aacad2a7941bb3101b09428039e3e17068a1261fa3e26c5a0dd2767ca56264f3bb5bf25358587a0878d50e698776375ab2ad9d9ddd6'
            '5c740b365d96854fee70d92f9f97e80afe3aedaec1c29f0e4126bee3e1387618405422f576bdb8c52a772bb3d1993e064575c8c5ada1e752fc41daff6afeb7ec')
b2sums=('9963b30e8e27952cd1bcfeb25f8f4c7391f307a7ae11df54d42a88640da750ef5a45cf2f23f6cd405705bf387d3132a29043c7291b1b3491b108ab96da56ef23'
        'e678bc807f498f201e983bfb616a373f487232c928fbb65919f1ea0308db2a376a92a2b61c4e54b7ef7b6f53354183d8118344738da76bffa4a518b27c672911'
        'c54b437f06d78baa1123ad0e16028f12068082cbfb9a51c64abc7f44d62499761304bf3a5f97e0374f5f9cf3de6bcbf8aab3bdbc576747eb794cd669ec26fab6'
        '287c67d156cabf8f965844062f2954bd1674e1e065287c5dfcc101611ec3a5d1d1c395ace7c37ee2c8eb2bfbe867c96126cfb02faa5a34cf5cb2392b1a7025e4')

build() {
  for package in footprints packages3D templates; do
     cmake \
       -B "build-$package" \
       -S "kicad-$package" \
       -DCMAKE_INSTALL_PREFIX=/usr
  done

  # Symbols are 'packed'
  cmake \
     -B "build-symbols" \
     -S "kicad-symbols" \
     -DCMAKE_INSTALL_PREFIX=/usr \
     -DKICAD_PACK_SYM_LIBRARIES=ON

  for package in symbols footprints packages3D templates; do
      cmake --build "build-$package"
  done
}

package_kicad-library() {
  pkgdesc="KiCad symbol, footprint and template libraries"

  for package in symbols footprints templates; do
    DESTDIR="$pkgdir" cmake --install "build-$package"
  done
}

package_kicad-library-3d() {
  pkgdesc="KiCad 3D model libraries"

  DESTDIR="$pkgdir" cmake --install build-packages3D
}

# vim:set ts=2 sw=2 et:
