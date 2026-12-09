# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=perl-b-keywords
pkgver=1.30
pkgrel=1
pkgdesc="Lists of reserved barewords and symbol names"
arch=('any')
license=('Artistic-1.0-Perl OR GPL-2.0-only')
url="https://metacpan.org/release/B-Keywords"
depends=('perl')
checkdepends=('perl-test-pod')
options=('!emptydirs')
source=("https://cpan.metacpan.org/authors/id/R/RU/RURBAN/B-Keywords-$pkgver.tar.gz")
sha512sums=('0783c4047f552cd7316edf6bb67e31bef2c567ab1c24c1c577fbf17448213bb04fe356b42b0642fd3a13fa0fb5ef3a12825a87e4b54bff2e49ff8caa807910fe')

build() {
  cd B-Keywords-$pkgver
  perl Makefile.PL INSTALLDIRS=vendor
  make
}

check() {
  cd B-Keywords-$pkgver
  make test
}

package() {
  cd B-Keywords-$pkgver
  make DESTDIR="$pkgdir" install
}
