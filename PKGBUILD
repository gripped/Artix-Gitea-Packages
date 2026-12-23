# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor: Jaroslav Lichtblau <dragonlord@aur.archlinux.org>

pkgname=gigolo
pkgver=0.6.1
pkgrel=1
pkgdesc="Remote filesystem management frontend"
arch=('x86_64')
url="https://docs.xfce.org/apps/gigolo/start"
license=('GPL-2.0-or-later')
depends=('gtk3' 'gvfs')
makedepends=('git' 'meson' 'xfce4-dev-tools')
source=("git+https://gitlab.xfce.org/apps/gigolo.git#tag=$pkgname-$pkgver")
sha256sums=('fb9a06474fbe8f6fd45a4ba5d05407af1b47260f94b88dcf347417d6c55c48fe')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
