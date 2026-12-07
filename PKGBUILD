# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=strongswan-openrc
pkgver=20261207
pkgrel=1
pkgdesc="${pkgname/-openrc//} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/strongswan-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'strongswan')
makedepends=('artix-appstream-generator')
provides=('init-strongswan')
conflicts=('init-strongswan')
source=("strongswan.initd"
        "charon.initd")
sha256sums=('8346bb14cf8ffe07933d2f71efc5f97a0459f1a5f110e77e3434e0222874e302'
            'c4e71912693cd2e675f8b515d090dd80ade848d1b63f499375b3d9804b365043')

package() {
    install -Dm755 "${srcdir}"/charon.initd "${pkgdir}"/etc/init.d/charon
    install -Dm755 "${srcdir}"/strongswan.initd "${pkgdir}"/etc/init.d/strongswan

    artix-appstream-generator strongswan openrc "${pkgdir}/usr/share/metainfo"
}

