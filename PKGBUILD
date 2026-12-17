# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Allan McRae <allan@archlinux.org>
# Contributor: Andrew Simmons <andrew.simmons@gmail.com>

pkgname=perl-archive-zip
pkgver=1.69
pkgrel=1
pkgdesc="Provide a perl interface to ZIP archive files"
arch=('any')
license=('Artistic-1.0-Perl' 'GPL-1.0-or-later')
url="https://search.cpan.org/dist/Archive-Zip/"
depends=('perl')
makedepends=('git')
checkdepends=('perl-io-string' 'unzip')
options=('!emptydirs')
source=("git+https://github.com/redhotpenguin/perl-Archive-Zip.git#tag=v$pkgver")
sha512sums=('00832f64af76f04cc0e4e5c201cc5f64a6b5b0ba618b7877909d681aecda0b8099294fb4833cd85c5f1c4938074e5219cf40c27a792072b66ee2851daafa46de')

build() {
  cd perl-Archive-Zip
  perl Makefile.PL INSTALLDIRS=vendor
  make
}

check() {
  cd perl-Archive-Zip
  make test
}


package() {
  cd perl-Archive-Zip
  make DESTDIR="${pkgdir}" install
}
