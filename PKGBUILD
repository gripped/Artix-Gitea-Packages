# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=openfire-openrc
pkgver=20261208
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/openfire-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'openfire')
makedepends=('artix-appstream-generator')
provides=('init-openfire')
conflicts=('init-openfire')
source=("${pkgname/-openrc/}.initd")
sha256sums=('63fe720f06ac584b7925c580efd391b9607cbcd74f98dbba7bab24296a48090e')

package() {
    install -Dm755 "${srcdir}"/openfire.initd "${pkgdir}"/etc/init.d/openfire

    artix-appstream-generator openfire openrc "${pkgdir}/usr/share/metainfo"
}
