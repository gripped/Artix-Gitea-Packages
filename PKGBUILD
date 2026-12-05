# Maintainer: artoo <artoo@artixlinux.org>

pkgname=cyrus-sasl-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC cyrus-sasl init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/cyrus-sasl-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-cyrus-sasl')
depends=('openrc' 'cyrus-sasl')
makedepends=('artix-appstream-generator')
conflicts=('init-cyrus-sasl')
source=("saslauthd.initd")
sha256sums=('9b5f5c652cf354e73b04b4f410b6b7303d5b1d76723ec4bf93d956ea14340e9a')

package() {
	install -Dm755 "${srcdir}"/saslauthd.initd "${pkgdir}"/etc/init.d/saslauthd

	artix-appstream-generator cyrus-sasl openrc "${pkgdir}/usr/share/metainfo"
}
