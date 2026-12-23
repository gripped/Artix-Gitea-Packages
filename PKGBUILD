# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Robin Candau <antiz@archlinux.org>

pkgname=xfce4-generic-slider
pkgver=1.1.1
pkgrel=1
pkgdesc="Xfce panel plugin for adjusting the value passed to a command"
arch=('x86_64')
url="https://docs.xfce.org/panel-plugins/xfce4-generic-slider/start"
license=('GPL-3.0-only')
depends=('xfce4-panel')
makedepends=('git' 'meson' 'xfce4-dev-tools')
source=("git+https://gitlab.xfce.org/panel-plugins/xfce4-generic-slider.git#tag=$pkgname-$pkgver")
sha256sums=('2dc955e3cd234315f3e232f9a2a439b72bb283f108c1dc737392dabae04e0318')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
