# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: Alessandro Sagratini

pkgname=inotify-tools
pkgver=4.26.298
pkgrel=1
pkgdesc="a C library and a set of command-line programs for Linux providing a simple interface to inotify."
arch=('x86_64')
url="https://github.com/inotify-tools/inotify-tools"
license=('GPL-2.0-only')
depends=('libgcc')
makedepends=('gcc' 'make' 'doxygen' 'rust')
options=('docs')
source=($pkgname-$pkgver.tar.gz::https://github.com/inotify-tools/inotify-tools/archive/refs/tags/$pkgver.tar.gz)
sha256sums=('b9f2b95e08b424b89f95c4cd8f154750d4f23c7435904cc0652864211225154d')

prepare() {
  cd "$srcdir"/$pkgname-$pkgver
}

build() {
  cd "$srcdir"/$pkgname-$pkgver
  make prefix=/usr
}

package() {
  cd "$srcdir"/$pkgname-$pkgver
  make DESTDIR="$pkgdir" prefix=/usr install install-doc
}
