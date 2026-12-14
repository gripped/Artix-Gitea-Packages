# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: David Roheim <david dot roheim at gmail dot com>
# Contributor: Chris Heien <chris.h.heien@gmail.com>
# Contributor: Jonny Gerold <jonny@fsk141.com>

pkgname=s3fs-fuse
pkgver=1.98
pkgrel=1
pkgdesc="FUSE-based file system backed by Amazon S3"
arch=('x86_64')
url="https://github.com/s3fs-fuse/s3fs-fuse/wiki"
license=('GPL-2.0-or-later')
depends=('fuse3' 'curl' 'libxml2')
makedepends=('git')
conflicts=('s3fs')
provides=('s3fs')
replaces=('s3fs')
source=("git+https://github.com/s3fs-fuse/s3fs-fuse.git#tag=v$pkgver")
sha512sums=('d5aac4387cc58870bbe266964e1c39bdabfba5e02a5ab4a5ec17b186cd0f1dd54156ea25165a27a84c63a1fd7081d7a54e852aff03a09a2c7895db52b2fe673e')

build() {
  cd "$srcdir/$pkgname"

  ./autogen.sh
  ./configure --prefix=/usr
  make
}

check() {
  make -C "$srcdir/$pkgname/src" check
}

package() {
  cd "$srcdir/$pkgname"
  make DESTDIR="$pkgdir/" install
}
