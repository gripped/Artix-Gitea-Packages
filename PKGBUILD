# Maintainer: Nebulosa <nebulosa2007-at-yandex-dot-ru>

pkgname=chawan
pkgver=0.5.5
pkgrel=1
pkgdesc='A text-mode web browser and pager for Unix-like systems'
arch=(x86_64)
url='https://chawan.net/'
license=(Unlicense)
depends=(
  glibc
  brotli
  libssh2
  openssl
  sh
)
makedepends=(git 'nim>=2.0.0')
source=("$pkgname::git+https://git.sr.ht/~bptato/chawan#tag=v$pkgver")
sha512sums=('626e28146c74c43fb67567e60d157c543dcdb13cc621801e94954081bae7d763d1e81861b315fd0002112cacef53587f027e88deb735920acf7e5f1fb3699e31')
b2sums=('d08f335af00906f3e45f174c5cece31e985d1e8675c902d9f3b4f0e6c4e328d73bc26b3712f7589d1f4d773e5c1b68bbae4c4b2882d7a37ac106be8b299eb847')

build() {
  cd "$pkgname"

  export CFLAGS+=" -ffile-prefix-map=$srcdir/="

  make LIBEXECDIR=/usr/lib/chawan
}

package() {
  cd "$pkgname"

  make DESTDIR="$pkgdir" PREFIX='/usr' LIBEXECDIR="$pkgdir/usr/lib/chawan" install
}
