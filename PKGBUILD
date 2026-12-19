# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Allan McRae <allan@archlinux.org>
# Contributor: Andrew Simmons <andrew.simmons@gmail.com>

pkgname=perl-archive-zip
pkgver=1.70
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
sha512sums=('ffd327083955c361f448904da07f9e58ae42aa11618fec90bf95506b9093a423b7cbab35e59b371b04d322cce1016b2fa2c65c35b623cbe83b4e240409818032')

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
