# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=vnstat-openrc
pkgver=20261229
pkgrel=1
pkgdesc="OpenRC vnstat init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/vnstat-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'vnstat')
makedepends=('artix-appstream-generator')
provides=('init-vnstat')
conflicts=('init-vnstat')
backup=('etc/conf.d/vnstatd')
source=("vnstatd.confd"
        "vnstatd.initd")
sha256sums=('e5820c6557cd578faf31c6d5060606e9fe4c024d5f91a90e9b4701c4677fbb5f'
            'e6d2a9d845211933b111dba80fd815848d77437ff4c98b92f0270cd2fac0ea2b')

package() {
    install -Dm755 "$srcdir/vnstatd.initd" "$pkgdir/etc/init.d/vnstatd"
    install -Dm644 "$srcdir/vnstatd.confd" "$pkgdir/etc/conf.d/vnstatd"

    artix-appstream-generator vnstat openrc "${pkgdir}/usr/share/metainfo"
}
