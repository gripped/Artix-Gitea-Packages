# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Balló György <ballogyor+arch at gmail dot com>
# Contributor: Robin Candau <antiz@archlinux.org>
# Contributor: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: TDY <tdy@gmx.com>

pkgname=parole
pkgver=4.20.1
pkgrel=1
pkgdesc="Modern media player based on the GStreamer framework"
arch=('x86_64')
url="https://docs.xfce.org/apps/parole/start"
license=('GPL-2.0-or-later')
groups=('xfce4-goodies')
depends=('dbus-glib' 'gst-plugins-base' 'gst-plugins-good' 'libnotify' 'libxfce4ui' 'xdg-utils')
makedepends=('git' 'meson' 'glib2-devel' 'python' 'xfce4-dev-tools')
optdepends=('gst-libav: Extra media codecs'
	    'gst-plugins-bad: Extra media codecs'
	    'gst-plugins-ugly: Extra media codecs')
source=("git+https://gitlab.xfce.org/apps/parole.git#tag=$pkgname-$pkgver")
sha256sums=('362723b2fb64c1b0cdd07dfe5c5088db96369e7c290603f4ff70855e108072af')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set ts=2 sw=2 et:
