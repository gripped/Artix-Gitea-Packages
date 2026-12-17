# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Firmicus <francois.archlinux.org>
# Contributor: Tom Killian <tomk@runbox.com>
# Contributor: FJ <joostef@gmail.com>

pkgname=perl-template-toolkit
pkgver=3.107
pkgrel=1
pkgdesc="Perl template processing system"
arch=('x86_64')
url="https://metacpan.org/release/Template-Toolkit"
license=('Artistic-1.0-Perl' 'GPL-1.0-or-later')
depends=('perl-appconfig' 'perl')
makedepends=('git')
checkdepends=('perl-image-info' 'perl-pod-pom' 'perl-test-leaktrace')
options=('!emptydirs')
source=("git+https://github.com/cpan-authors/Template2.git#tag=v$pkgver")
sha512sums=('bf5139d3861935c71cce21699a3e6075e92916b5912490802c0cb5d8f30da0cbedffb911654be53851e4056791cb8fe94e8c519e566bf6b704701d96d31d4f7d')

build() {
  cd Template2
  perl Makefile.PL INSTALLDIRS=vendor TT_ACCEPT=y
  make
}

check() {
  cd Template2
  make test
}

package() {
  cd Template2
  # Upstream excludes the experimental Template::Map from CPAN releases.
  echo '/Template/Map\.pm$' > INSTALL.SKIP
  make install DESTDIR="${pkgdir}"
}
