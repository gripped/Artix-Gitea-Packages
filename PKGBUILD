# Maintainer: artoo <artoo@artixlinux.org>

pkgname=lvm2-openrc
pkgver=20261204
pkgrel=2
pkgdesc="OpenRC lvm2 init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/lvm2-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-lvm2')
depends=('device-mapper-openrc' 'lvm2')
makedepends=('artix-appstream-generator')
conflicts=('init-lvm2')
backup=('etc/conf.d/lvm')
source=("lvm.confd"
        "lvm.initd"
        "lvm-monitoring.initd"
        "lvmpolld.initd")
#         "lvmlockd.initd"
sha256sums=('70318500ade549f6587033ed18e89f35d77478d812765629783fbb47e82e209b'
            'd5fa0d21ff28cf50198699c1049470fef00ed725e8f8744341f184e095bd27d5'
            '46604a5e759883de2758af947390e2a3af81b8977733540185a55484628f13b7'
            'c2ecb427721be25e42386b73f278da08944c40676acb3fe7124bc2239a5f7651')

package() {
    install -Dm644 "${srcdir}"/lvm.confd "${pkgdir}"/etc/conf.d/lvm

    for f in lvm lvm-monitoring lvmpolld; do
        install -Dm755 "${srcdir}"/"$f".initd "${pkgdir}"/etc/init.d/"$f"
    done

    artix-appstream-generator lvm2 openrc "${pkgdir}/usr/share/metainfo"
}


