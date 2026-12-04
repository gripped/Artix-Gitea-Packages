# Maintainer: artoo <artoo@artixlinux.org>

pkgname=openldap-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC openldap init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/openldap-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-openldap')
depends=('openrc' 'openldap')
makedepends=('artix-appstream-generator')
conflicts=('init-openldap')
backup=('etc/conf.d/slapd')
source=("slapd.confd"
        "slapd.initd")
sha256sums=('77498f950014e63a0d1844cae4bdf1d57ce30a33fe5a43c0bc7978047a73f678'
            '2d1b536b925a24513e4519428955449a654d89d72305a5f04f28d78061d0ec22')

package() {
    install -Dm644 "${srcdir}"/slapd.confd "${pkgdir}"/etc/conf.d/slapd
    install -Dm755 "${srcdir}"/slapd.initd "${pkgdir}"/etc/init.d/slapd

    artix-appstream-generator openldap openrc "${pkgdir}/usr/share/metainfo"
}
