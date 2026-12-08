# Maintainer: artoo <artoo@artixlinux.org>

pkgname=mailman-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC mailman init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/mailman-openrc'
license=('GPL-2.0-or-later')
provides=('init-mailman')
depends=('openrc' 'mailman3')
makedepends=('artix-appstream-generator')
conflicts=('init-mailman')
source=("mailman.initd")
sha256sums=('870d52074566fd25dda39dc424b3f33122dbe7bd609c891f70c91ee67344dc82')

package() {
    install -Dm755 "${srcdir}"/mailman.initd "${pkgdir}"/etc/init.d/mailman

	artix-appstream-generator mailman3 openrc "${pkgdir}/usr/share/metainfo"
}


