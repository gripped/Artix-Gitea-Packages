# Maintainer: artoo <artoo@artixlinux.org>

pkgname=hdparm-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC hdparm init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/hdparm-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-hdparm')
depends=('openrc' 'hdparm')
makedepends=('artix-appstream-generator')
conflicts=('init-hdparm')
backup=('etc/conf.d/hdparm')
source=("hdparm.confd"
        "hdparm.initd")
sha256sums=('37c95ff723fa578e9039613d09dbf790d99113a318c065422986c744519214e9'
            '05b264cadc84984f773cd555af322b41fdb13da7cb2ca60d8a7d590ddf4d5e5f')

package() {
    install -Dm644 "${srcdir}"/hdparm.confd "${pkgdir}"/etc/conf.d/hdparm
    install -Dm755 "${srcdir}"/hdparm.initd "${pkgdir}"/etc/init.d/hdparm

    artix-appstream-generator hdparm openrc "${pkgdir}/usr/share/metainfo"
}

