# Maintainer: artoo <artoo@artixlinux.org>

pkgname=bind-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC bind init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/bind-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-named' 'init-bind')
depends=('openrc' 'bind')
makedepends=('artix-appstream-generator')
conflicts=('init-named' 'init-bind')
backup=('etc/conf.d/named')
source=("named.confd"
        "named.initd")
sha256sums=('3cf1ab72446cb9417de916e4cd732f2056fb74d2c6f03da6741b7bae8c415448'
            '2bbc50b066c766d16abbba876c31297763accb9e6ea69ccd04e1283c13a2d98f')

package() {
    install -Dm755 "${srcdir}"/named.initd "${pkgdir}"/etc/init.d/named
    install -Dm644 "${srcdir}"/named.confd "${pkgdir}"/etc/conf.d/named

    artix-appstream-generator bind openrc "${pkgdir}/usr/share/metainfo"
}
