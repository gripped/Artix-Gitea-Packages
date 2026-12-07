# Maintainer: Nebulosa <nebulosa2007-at-yandex-dot-ru>

pkgname=chawan
pkgver=0.5.4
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
sha512sums=('2d8d75c14a1084dc8e032f171b9f23fe95726858a00797a081a951b72a0bf3ef72b57f282b94171a68a4779967cfaabad3ce3b158e311b92f7a657e676d22b40')
b2sums=('7a3647f1c5d5196f185bb3e8479242d0d3bd8ff6a885343338428b712047b276ceb9357e86af9d2db28723747f0b9700e354339690419856b1b7501f6f3ebff6')

build() {
  cd "$pkgname"

  export CFLAGS+=" -ffile-prefix-map=$srcdir/="

  make LIBEXECDIR=/usr/lib/chawan
}

package() {
  cd "$pkgname"

  make DESTDIR="$pkgdir" PREFIX='/usr' LIBEXECDIR="$pkgdir/usr/lib/chawan" install
}
