# Maintainer: Nathan <ndowens@artixlinux.org>

pkgname=tailscale-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC init script for tailscale"
arch=('any')
url='https://gitea.artixlinux.org/packages/tailscale-openrc'
license=('GPL-2.0-or-later')
depends=('tailscale' 'openrc')
makedepends=('artix-appstream-generator')
provides=('init-tailscale')
conflicts=('init-tailscale')
source=('tailscaled'{,.confd})
sha256sums=('3e064cd38f3b832887eed86f440d650af2445ad9d8bc74600d259cd910d8e4bb'
            '06f04d9add861580c420b6207525bfc21112d9b1c9ad9e55caf77fc06f278095')

package() {
  install -Dm755 "$srcdir"/tailscaled -t "$pkgdir"/etc/init.d
  install -Dm644 "$srcdir"/tailscaled.confd "$pkgdir"/etc/conf.d/tailscaled

  artix-appstream-generator tailscale openrc "${pkgdir}/usr/share/metainfo"
}

# vim:set ts=2 sw=2 et:
