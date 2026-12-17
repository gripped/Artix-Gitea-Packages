# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Lukas Jirkovsky <l.jirkovsky@gmail.com>
# Contributor: TDY <tdy@gmx.com>
# Contributor: zhuqin <zhuqin83@gmail.com>

pkgname=diffuse
pkgver=0.11.0
pkgrel=3
pkgdesc='Graphical tool for merging and comparing text files'
arch=(any)
url='https://github.com/MightyCreak/diffuse'
license=(GPL-2.0-or-later)
depends=(gtk3 python-cairo python-gobject)
makedepends=(appstream git meson ninja)
source=("git+$url#tag=v$pkgver"
        diffuse-window-icon.patch
        diffuse-window-size.patch)
b2sums=('ed9eaf929eb1daebb942d992626f3367d924dae6c3337f464efcd1438a26e537792205b83751e3e923ec1ad3d3ae76293e6dddcb0c583309149376910e59dd12'
        'cbdbfd804802b4cb611594c8eaf15e5cc25709b9ab5cbed0d60167852ccc61bd90b940440cbcc02aabc97869ed8324a0213929222288208b07fdca3863c7badf'
        '63ff90103ae13861bbad26beb1ff1989ba3ccf22f5555734776b65820fb596dc7cb50024bc6652fb64f25949c0f228603cf566e0e710eefcdc953f35bcd8405c')

prepare() {
  cd $pkgname

  # Set application prgname and window icon
  # https://github.com/MightyCreak/diffuse/pull/271
  git apply -3 ../diffuse-window-icon.patch

  # Fix window size growing with client-side decorations
  # https://github.com/MightyCreak/diffuse/pull/273
  git apply -3 ../diffuse-window-size.patch

  # Install metainfo file to correct location
  # https://github.com/MightyCreak/diffuse/pull/272
  sed -i "s/'appdata'/'metainfo'/g" data/meson.build
}

build() {
  artix-meson build $pkgname -D b_ndebug=true
  ninja -C build
}

check() {
  ninja -C build test
}

package() {
  DESTDIR="$pkgdir" ninja -C build install

  python -m compileall -d /usr/share "$pkgdir/usr/share"
  python -O -m compileall -d /usr/share "$pkgdir/usr/share"
}
