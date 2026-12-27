# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=perl-ppi
pkgver=1.298
pkgrel=1
pkgdesc="Parse, Analyze and Manipulate Perl (without perl)"
arch=('any')
license=('Artistic-1.0-Perl' 'GPL-1.0-or-later')
url="https://metacpan.org/release/PPI"
depends=('perl-clone' 'perl-params-someutil' 'perl-task-weaken' 'perl-safe-isa' 'perl-yaml-pp')
makedepends=('perl-class-inspector' 'perl-test-nowarnings' 'perl-test-object'
             'perl-test-subcalls')
options=('!emptydirs')
source=("https://www.cpan.org/authors/id/M/MI/MITHALDU/PPI-$pkgver.tar.gz")
sha512sums=('7d2814c346952a9dd0023ffd78b6dd73f156ba2206647c6e862b93d0462140e7458ef0be58523c484b4920f4dab5cdcf7970b12c0792af25e9ccd9e0187c641e')

build() {
  cd PPI-$pkgver
  perl Makefile.PL INSTALLDIRS=vendor
  make
}

check() {
  cd PPI-$pkgver
  make test
}

package() {
  cd PPI-$pkgver
  make DESTDIR="$pkgdir" install
}
