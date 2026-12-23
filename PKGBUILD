# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Evangelos Foutras <foutrelis@archlinux.org>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor: Alexander F Rødseth <xyproto@archlinux.org>
# Contributor: Bartłomiej Piotrowski
# Contributor: AndyRTR <andyrtr@archlinux.org>
# Contributor: Ronald van Haren <ronald.archlinux.org>

pkgname=ristretto
pkgver=0.14.1
pkgrel=1
pkgdesc="A fast and lightweight picture viewer for Xfce"
arch=('x86_64')
url="https://docs.xfce.org/apps/ristretto/start"
license=('GPL-2.0-or-later')
groups=('xfce4-goodies')
depends=('exo' 'libxfce4ui' 'xfconf' 'tumbler' 'libexif' 'file')
makedepends=('git' 'glib2-devel' 'meson' 'python' 'xfce4-dev-tools')
source=("git+https://gitlab.xfce.org/apps/ristretto.git#tag=$pkgname-$pkgver")
sha256sums=('8af91e10143d28e58a8dda313f0a6571817aa2124150e7e21a003d838052ce06')

build() {
  artix-meson $pkgname build \
    --localstatedir=/var
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
