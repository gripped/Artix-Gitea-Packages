# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor: contact@tiotrom.com
# Contributor: nsz32 <nszabo2 at gmail dot com>, bittin

pkgname=xfce4-docklike-plugin
pkgver=0.5.2
pkgrel=1
pkgdesc="A modern, docklike, minimalist taskbar for XFCE"
arch=('x86_64')
url="https://docs.xfce.org/panel-plugins/xfce4-docklike-plugin/start"
license=('GPL-3.0-or-later')
depends=('xfce4-panel' 'libxfce4windowing' 'libxfce4ui' 'gtk3' 'cairo' 'glib2' 'exo')
makedepends=('git' 'meson' 'xfce4-dev-tools')
source=("git+https://gitlab.xfce.org/panel-plugins/xfce4-docklike-plugin.git#tag=$pkgname-$pkgver")
sha256sums=('7e2cf7aa41625855d20bfbafab61ade9cb34537b2595a54a88a24b277abf506c')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
