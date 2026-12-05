# Maintainer: artoo <artoo@artixlinux.org>

pkgname=cups-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC cups init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/cups-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-cups')
depends=('cups' 'openrc' 'avahi-openrc')
makedepends=('artix-appstream-generator')
conflicts=('init-cups')
source=("cupsd.initd")
sha256sums=('d808de1c4c21fc5bfbf5d5182d89d31bb6fb1e9e115bcab627d669b964bc7222')

package() {
	install -Dm755 "${srcdir}"/cupsd.initd "${pkgdir}"/etc/init.d/cupsd

	artix-appstream-generator cups openrc "${pkgdir}/usr/share/metainfo"
}
