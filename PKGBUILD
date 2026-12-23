# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Christian Hesse <arch@eworm.de>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor:  TDY <tdy@gmx.com>
# Contributor: Marc St-Laurent <mstlaurent@canada.com>

pkgname=xfmpc
pkgver=0.4.1
pkgrel=1
pkgdesc='A graphical GTK+ MPD client focusing on low footprint'
arch=('x86_64')
url='https://docs.xfce.org/apps/xfmpc/start'
license=('GPL-2.0-or-later')
depends=('libxfce4ui' 'libmpd')
makedepends=('git' 'meson' 'vala' 'xfce4-dev-tools')
source=("git+https://gitlab.xfce.org/apps/xfmpc.git#tag=$pkgname-$pkgver")
sha256sums=('55f211fb9e6309cbe3a9a4cc7a790b58885ba6ef06f92b266920e0e025f3e6ee')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
