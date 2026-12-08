# Maintainer: Nathan <ndowens@artixlinux.org>

pkgname=v2ray-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC v2ray init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/v2ray-openrc'
license=('GPL-2.0-or-later')
provides=('init-v2ray')
depends=('openrc' 'v2ray')
makedepends=('artix-appstream-generator')
conflicts=('init-v2ray')
source=("v2ray.initd")
sha256sums=('643a19c0daaf20605cb466cfba3c0af075b9854d1093edcdd7ba218284f14d11')

package() {
    install -Dm755 "${srcdir}"/v2ray.initd "${pkgdir}"/etc/init.d/v2ray

    artix-appstream-generator v2ray openrc "${pkgdir}/usr/share/metainfo"
}

