# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Caleb Maclennan <caleb@alerque.com>
# Contributor: Ronald van Haren <ronald.archlinux.org>
# Contributor: damir <damir@archlinux.org>
# Contributor: Tobias Powalowski <t.powa@gmx.de>

pkgname=pstoedit
pkgver=4.4
pkgrel=1
pkgdesc='Translates PostScript and PDF graphics into other vector formats'
arch=(x86_64)
url='https://www.pstoedit.com'
_url="https://github.com/woglu/$pkgname"
license=(GPL-2.0-only)
depends=(gd
         glibc
         imagemagick
         libgcc
         libstdc++
         plotutils)
makedepends=(autoconf-archive
             ghostscript
             texlive-{basic,bin,latex{,recommended}}) # all that for a man page
_archive="$pkgname-$pkgver"
source=("$_url/archive/refs/tags/v$pkgver/$_archive.tar.gz")
sha256sums=('da1ba1f1ef9c96f2b8845fafb430f0492314eafb7570976f4c5b44a97bb20fd3')

prepare() {
	cd "$_archive"
	autoreconf -vi
}

build() {
	cd "$_archive"
	./configure --prefix=/usr
	make
}

package() {
	cd "$_archive"
	make DESTDIR="$pkgdir" install
}
