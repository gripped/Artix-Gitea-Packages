# Maintainer: artoo <artoo@artixlinux.org>

pkgname=rpcbind-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC rpcbind init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/rpcbind-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-rpcbind')
depends=('openrc' 'rpcbind')
makedepends=('artix-appstream-generator')
conflicts=('init-rpcbind')
backup=('etc/conf.d/rpcbind')
source=("rpcbind.confd"
        "rpcbind.initd")
sha256sums=('cfe28557f14afc1b93537c5c41abdd12d8142a8f08eafaa0bc6b3ba02dc2aed0'
            '58df0feb6ed546873d2d0a962fa859e94cfab0cfd5e9cb7e7ba5cdda8742a1a7')

package() {
    install -Dm755 "${srcdir}"/rpcbind.initd "${pkgdir}"/etc/init.d/rpcbind
    install -Dm644 "${srcdir}"/rpcbind.confd "${pkgdir}"/etc/conf.d/rpcbind

    artix-appstream-generator rpcbind openrc "${pkgdir}/usr/share/metainfo"
}
