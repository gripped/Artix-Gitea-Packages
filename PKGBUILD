# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=trojan-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC script for trojan"
arch=('any')
url='https://gitea.artixlinux.org/packages/trojan-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'trojan')
makedepends=('artix-appstream-generator')
provides=('init-trojan')
conflicts=('init-trojan')
source=('trojan.initd')
b2sums=('8c021142a6c59dc2fde43bdc75d80c784600583aa997d4bc74539963ec41bdb7a15e57eb7b31ff4ea69e6d3f0034df8bf04fa3f971ca927d306bd9fe12ef9ab5')

package() {
  install -Dm755 "$srcdir"/trojan.initd "$pkgdir"/etc/init.d/trojan

  artix-appstream-generator trojan openrc "${pkgdir}/usr/share/metainfo"


}

# vim:set ts=2 sw=2 et:
