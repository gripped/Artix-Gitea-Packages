# Maintainer: Felix Yan <felixonmars@gmail.com>
# Contributor: Kevin Piche <kevin@archlinux.org>
# Contributor: Manolis Tzanidakis

pkgname=perl-timedate
pkgver=2.39
pkgrel=1
pkgdesc="Date formating subroutines"
arch=('any')
license=('GPL-1.0-or-later' 'Artistic-1.0-Perl')
url="https://search.cpan.org/dist/TimeDate/"
depends=('perl')
makedepends=('git')
replaces=('timedate')
provides=('timedate')
options=('!emptydirs')
source=("git+https://github.com/cpan-authors/TimeDate.git#tag=v$pkgver")
sha512sums=('135a0255f18e2b82310bc9f942a05a6cf36de483b1ab3ee7cc27f16277abd6a991466e4bc986a9a935e9186b423aaff3c9f494b45e741b06c121a5021eef222f')

build() {
  cd TimeDate
  perl Makefile.PL INSTALLDIRS=vendor
  make
}

check() {
  cd TimeDate
  make test
}

package() {
  cd TimeDate
  make install DESTDIR="$pkgdir"
}
