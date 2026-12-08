# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=spice-vdagent-openrc
pkgver=20261208
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/spice-vdagent-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'spice-vdagent')
makedepends=('artix-appstream-generator')
provides=('init-spice-vdagent')
conflicts=('init-spice-vdagent')
backup=("etc/conf.d/${pkgname/-openrc/}")
source=("${pkgname/-openrc/}.initd"
	"${pkgname/-openrc/}.confd")
sha256sums=('9f4475d1974d4f8d3368001464929ba2b237f8e93c79b84524df343e39bee088'
            '50dc90de28c68dc95000b88c9e00d01dc9d3fc338c93dc9540e0b01d40b90ae6')

package() {
  install -Dm755 "$srcdir/spice-vdagent.initd" "$pkgdir/etc/init.d/spice-vdagent"
  install -Dm644 "$srcdir/spice-vdagent.confd" "$pkgdir/etc/conf.d/spice-vdagent"

  artix-appstream-generator spice-vdagent openrc "${pkgdir}/usr/share/metainfo"
}

