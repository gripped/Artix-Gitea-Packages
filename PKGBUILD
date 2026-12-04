# Maintainer: artoo <artoo@artixlinux.org>

pkgname=gpm-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC gpm init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/gpm-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-gpm')
depends=('openrc' 'gpm')
makedepends=('artix-appstream-generator')
conflicts=('init-gpm')
backup=('etc/conf.d/gpm')
source=("gpm.confd"
        "gpm.initd")
sha256sums=('73e7483fdc4b12ab4225a4cb13bbe7da71b07b9e69b17e3a6a4c63cb5e2287c8'
            'fa9e32999e2ffb699338f150f3e7f3c18dde1c3472feb1d9cb84e15659472e2c')

package() {
    install -Dm755 "${srcdir}"/gpm.initd "${pkgdir}"/etc/init.d/gpm
    install -Dm755 "${srcdir}"/gpm.confd "${pkgdir}"/etc/conf.d/gpm

    artix-appstream-generator gpm openrc "${pkgdir}/usr/share/metainfo"
}
