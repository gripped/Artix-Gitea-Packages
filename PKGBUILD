# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=tor-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC tor init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/tor-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'tor')
makedepends=('artix-appstream-generator')
provides=('init-tor')
conflicts=('init-tor')
backup=('etc/conf.d/tor')
source=("tor.confd"
        "tor.initd")
sha256sums=('ff97bcf48d7e1bb95a71ab8953c8f719a8c0e0da45b231ef538968340291066e'
            '943e544b1e70600da1fdfa653b48356929ad69c0f1b1dde7b2aab1e02eca4bf7')

package() {
    install -Dm755 "${srcdir}"/tor.confd "${pkgdir}"/etc/conf.d/tor
    install -Dm755 "${srcdir}"/tor.initd "${pkgdir}"/etc/init.d/tor

    artix-appstream-generator tor openrc "${pkgdir}/usr/share/metainfo"
}
