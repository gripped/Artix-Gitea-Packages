# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: Dan McGee <dan@archlinux.org>

pkgname=dash
pkgver=0.5.13.6
pkgrel=1
pkgdesc='POSIX compliant shell that aims to be as small as possible'
url='http://gondor.apana.org.au/~herbert/dash/'
arch=(x86_64)
license=(
  BSD-3-Clause
  GPL-2.0-or-later
)
depends=(
  glibc
  libedit
  libedit.so
)
install=dash.install
source=(
  https://git.kernel.org/pub/scm/utils/dash/dash.git/snapshot/${pkgname}-${pkgver}.tar.gz
)
sha512sums=('71ffe0b8cce03278dc2a4a0d94a3e0b6497eae49b36f42914b392f22bcb304a31ace97ee57253d44f1f439bffc6f1ef42086131919a4790c824d898a4a9d9d5e')
b2sums=('59f35dd10de50bb3f4be93cea232c3b98c5c7af69c7ba8664ec716030a253ff731e7f4c4a59c56edaa1ea7b2ccd84842b87dc70ba53a78dcd5f134c6eb536f3f')

prepare() {
  cd ${pkgname}-${pkgver}
  autoreconf -fiv
}

build() {
  cd ${pkgname}-${pkgver}
  ./configure \
    --prefix=/usr \
    --bindir=/usr/bin \
    --mandir=/usr/share/man \
    --exec-prefix="" \
    --with-libedit
  make V=1
}

package() {
  cd ${pkgname}-${pkgver}
  make DESTDIR="${pkgdir}" install
  install -Dm 644 COPYING -t "${pkgdir}/usr/share/licenses/${pkgname}"
}
