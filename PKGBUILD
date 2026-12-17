# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: kevin <kevin@archlinux.org>
# Contributor: Tobias Kieslich <tobias@justdreams.de>

pkgname=perl-libintl-perl
pkgver=1.38
pkgrel=1
pkgdesc="Perl Module: Localization support"
arch=('x86_64')
license=('GPL-3.0-or-later')
url="https://search.cpan.org/dist/libintl-perl"
depends=('coreutils' 'gettext' 'perl')
makedepends=('git')
options=('!emptydirs')
source=("git+https://github.com/gflohr/libintl-perl.git#tag=v$pkgver")
sha512sums=('326eca2e8b29219b7fe0c29af7c786f7cd6ddee118c6acee703c4a0973c69978a45317fb8dff5818114557bd2fa7a996a40cdfa6a7d80e52fbb9ab94055158da')

build() {
  cd libintl-perl
  perl Makefile.PL INSTALLDIRS=vendor
  make
}

check() {
  cd libintl-perl
  make test
}

package() {
  cd libintl-perl
  PERL_USE_UNSAFE_INC=1 \
  make install DESTDIR="$pkgdir"
}
