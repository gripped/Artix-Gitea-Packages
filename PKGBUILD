# Maintainer: Balló György <ballogyor+arch at gmail dot com>
# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Jaroslav Lichtblau <dragonlord@aur.archlinux.org>
# Contributor: Alexander Fehr <pizzapunk@gmail.com>
# Contributor: Pantelis Panayiotou <p.panayiotou@gmail.com>
# Contributor: loqs <bugs-archlinux@entropy-collector.net>

pkgname=catfish
pkgver=4.20.2
pkgrel=1
pkgdesc="Versatile file searching tool"
arch=('any')
url="https://docs.xfce.org/apps/catfish/start"
license=('GPL-2.0-or-later')
depends=('dbus-python' 'gtk3' 'python-cairo' 'python-gobject' 'python-pexpect' 'xdg-utils'
         'xfconf' 'which')
makedepends=('git' 'meson')
optdepends=('plocate: search in locate index'
            'zeitgeist: search in zeitgeist index')
source=("git+https://gitlab.xfce.org/apps/catfish.git#tag=$pkgname-$pkgver")
sha256sums=('940b58771283618660290dab215b21bb75582f761400677351915cffb85893ae')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}
