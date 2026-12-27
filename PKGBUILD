# Maintainer: Caleb Maclennan <caleb@alerque.com>
# Contributor: schuay <jakob.gruber@gmail.com>
# Contributor: sezanzeb for the 4.0.0 PKGBUILD.
# Contributor: Stefan Husmann <stefan-husmann@t-online.de>
# Contributor: Andrea Scarpino <andrea@archlinux.org>

pkgname=soundconverter
pkgver=4.2.2
pkgrel=1
pkgdesc='A simple sound converter application for GNOME'
arch=(any)
license=(GPL-3.0-only)
url=https://soundconverter.org
_url="https://github.com/kassoulet/$pkgname"
depends=(gst-plugins-base
         gst-plugins-good
         gst-python
         gtk3
         python-gobject)
makedepends=(meson)
optdepends=('gst-plugins-bad: Convert to AAC format'
            'gst-plugins-ugly: Add Xing header to MP3 format'
            'gst-libav: Convert to WMA format')
_archive="$pkgname-$pkgver"
source=("$_url/archive/refs/tags/$pkgver/$_archive.tar.gz")
sha256sums=('e33c2244d5810552ff78b2b6627e22d905078c2872448dbd1e294cd831c7d315')

build() {
	cd "$_archive"
	artix-meson . build
	meson compile -C build
}

package() {
	cd "$_archive"
	meson install -C build --destdir "$pkgdir"
}
