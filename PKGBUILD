# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=perl-class-xsaccessor
_pkgname=Class-XSAccessor
pkgver=1.27
pkgrel=1
pkgdesc='Fast access generation module for Perl'
arch=(x86_64)
url='https://github.com/tsee/Class-XSAccessor'
license=('GPL-1.0-or-later OR Artistic-1.0-Perl')
depends=(glibc perl)
makedepends=(git)
options=(!emptydirs)
source=("$pkgname::git+$url#tag=${_pkgname}-${pkgver}")
sha512sums=('e3558a4152cccee527040a3697e42a1d05bd94e7acbaa56bfe354937c8ae234d605a1afd6c4fa5cd866cae81b890e4d3fade712cef41ea36846593e1676a1d1b')
b2sums=('41fd59e7bc3cdc326ca8609f66c81fee4753214cacf8240515d35ebe4fe942084fed74623f41f88a97951a61c0cba8468cd8dda808f5bb5122f887a675a77152')

build() {
  cd "$pkgname"

  unset PERL_MM_OPT PERL5LIB PERL_LOCAL_LIB_ROOT
  export PERL_MM_USE_DEFAULT=1 PERL_AUTOINSTALL=--skipdeps

  perl Makefile.PL NO_PACKLIST=1 NO_PERLLOCAL=1
  make
}

package() {
  cd "$pkgname"
  unset PERL5LIB PERL_LOCAL_LIB_ROOT

  make install INSTALLDIRS=vendor DESTDIR="$pkgdir"
}
