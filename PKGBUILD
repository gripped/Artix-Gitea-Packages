# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=bumblebee-openrc
pkgver=20261206
pkgrel=1
pkgdesc="OpenRC bumblebee init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/bumblebee-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('bumblebee-init')
depends=('openrc' 'bumblebee')
makedepends=('artix-appstream-generator')
conflicts=('bumblebee-init')
backup=('etc/conf.d/bumblebee')
source=("bumblebee.confd"
        "bumblebee.initd")
sha256sums=('9e0287f542cff0fd3452a0c3d6d427a3404706c93ac9a00f4d99fe52ed596d75'
            '9edfc6fa88d72f2c7faf6f7c39f7a416ee33cf1cd558626d55268e99413a0876')

package() {
    install -Dm755 "${srcdir}"/bumblebee.initd "${pkgdir}"/etc/init.d/bumblebee
    install -Dm644 "${srcdir}"/bumblebee.confd "${pkgdir}"/etc/conf.d/bumblebee

    artix-appstream-generator bumblebee openrc "${pkgdir}/usr/share/metainfo"
}
