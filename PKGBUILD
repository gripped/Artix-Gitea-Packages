# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=matterbridge-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC script for matterbridge"
arch=('any')
url='https://gitea.artixlinux.org/packages/matterbridge-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'matterbridge')
makedepends=('artix-appstream-generator')
provides=('init-matterbridge')
conflicts=('init-matterbridge')
source=('matterbridge.initd')
b2sums=('eef7511d82fa5e549fa3297b59e29543a9328d07de5ef7e9effb41694d4a6cdf2a9f03b2156c553867d9d88579f14dc89b17b381f24a6673418a27a1b100abff')

package() {
  cd "$srcdir"
  install -Dm755 matterbridge.initd "$pkgdir"/etc/init.d/matterbridge

  artix-appstream-generator matterbridge openrc "${pkgdir}/usr/share/metainfo"
}

# vim:set ts=2 sw=2 et:
