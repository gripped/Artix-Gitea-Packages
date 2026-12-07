# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=intel-undervolt-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC script for intel-undervolt"
arch=('any')
url='https://gitea.artixlinux.org/packages/intel-undervolt-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'intel-undervolt')
makedepends=('artix-appstream-generator')
provides=('init-intel-undervolt')
conflicts=('init-intel-undervolt')
source=('intel-undervolt.initd')
b2sums=('2e38d9c7887aa41a5eb9453c427311107f328c206869d8fbace76f4a18abaa63ed5b857687d6e70a8692a783bf7deb5537ac63b9d9bbef77d5697348a53c2d99')

package() {
  install -Dm755 "$srcdir"/intel-undervolt.initd "$pkgdir"/etc/init.d/intel-undervolt

  artix-appstream-generator coturn openrc "${pkgdir}/usr/share/metainfo"
}

# vim:set ts=2 sw=2 et:
