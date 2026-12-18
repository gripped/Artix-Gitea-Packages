# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=perl-ppi
pkgver=1.294
pkgrel=1
pkgdesc="Parse, Analyze and Manipulate Perl (without perl)"
arch=('any')
license=('Artistic-1.0-Perl' 'GPL-1.0-or-later')
url="https://metacpan.org/release/PPI"
depends=('perl-clone' 'perl-params-someutil' 'perl-task-weaken' 'perl-safe-isa' 'perl-yaml-pp')
makedepends=('perl-class-inspector' 'perl-test-nowarnings' 'perl-test-object'
             'perl-test-subcalls')
options=('!emptydirs')
source=("https://cpan.metacpan.org/authors/id/M/MI/MITHALDU/PPI-$pkgver.tar.gz")
sha512sums=('03d564a516b340cb70aa028283fd1096f7f5fc8a74dfc7a61b4678df1c520006cd5542bb815768ae373ae148b4fd0a0a9f263134f41888eed3a10d43e2b79ccf')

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
