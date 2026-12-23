# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Caleb Maclennan <caleb@alerque.com>
# Contributor: Ronald van Haren <ronald.archlinux.org>
# Contributor: damir <damir@archlinux.org>
# Contributor: Tobias Powalowski <t.powa@gmx.de>

pkgname=pstoedit
pkgver=4.5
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
sha256sums=('bf61af497b22d0e81247277c85f7e2d0d36e9542439aeee3245e26a18cc809e6')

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
