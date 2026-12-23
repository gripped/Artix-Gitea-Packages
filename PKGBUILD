# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Tom Gundersen <teg@jklm.no>
# Contributor: Andrea Scarpino <andrea@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>

pkgname=libmp4v2
pkgver=2.1.4
pkgrel=1
epoch=1
pkgdesc="A C/C++ library to create, modify and read MP4 files"
arch=('x86_64')
license=('MPL-1.1')
url="https://mp4v2.org/"
depends=('glibc' 'libgcc' 'libstdc++')
source=("https://github.com/enzo1982/mp4v2/releases/download/v$pkgver/mp4v2-$pkgver.tar.bz2")
sha512sums=('1116a16e214ab4b1856d995e22010fddd5aaa4a6d130cbf6e2818f62c6522423552a93e7fe078453b05888c4d044d720b436b953d91642a16b5e72f7a1216762')

build() {
  cd mp4v2-$pkgver
  ./configure --prefix=/usr
  make
}

package() {
  cd mp4v2-$pkgver
  make DESTDIR="$pkgdir" install
  make DESTDIR="$pkgdir" install-man
}
