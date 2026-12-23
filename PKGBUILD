# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Evangelos Foutras <foutrelis@archlinux.org>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor: AndyRTR <andyrtr@archlinux.org>
# Contributor: Tobias Kieslich <tobias (at) archlinux.org>

pkgname=xfce4-smartbookmark-plugin
pkgver=0.6.1
pkgrel=1
pkgdesc="Allows you to send requests directly to your browser and perform a custom search"
arch=('x86_64')
url="https://docs.xfce.org/panel-plugins/xfce4-smartbookmark-plugin/start"
license=('GPL-2.0-or-later')
groups=('xfce4-goodies')
depends=('xfce4-panel')
makedepends=('git' 'libxt' 'meson' 'xfce4-dev-tools')
source=("git+https://gitlab.xfce.org/panel-plugins/xfce4-smartbookmark-plugin.git#tag=$pkgname-$pkgver"
        xfce4-smartbookmark-plugin-archlinux.patch)
sha256sums=('d0ab801d2526ff892d5ea3e141a1f7fa9f96b6132fb9ebaf5d8f60ce6929f541'
            '56eaad2bbe83e8b2e1b28389aa24c56d80f0abdd1afaf339f4426a96ba678026')

prepare() {
  cd $pkgname

  # Replace Debian URLs by Arch ones
  patch -Np1 -i "$srcdir"/xfce4-smartbookmark-plugin-archlinux.patch
}

build() {
  artix-meson $pkgname build \
    --localstatedir=/var
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
