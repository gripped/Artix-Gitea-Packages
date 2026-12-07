# Maintainer: nous@artixlinux.org

pkgname=uptimed-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC uptimed init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/uptimed-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'uptimed')
makedepends=('artix-appstream-generator')
provides=('init-uptimed')
conflicts=('init-uptimed')
source=("uptimed.initd")
sha256sums=('3bc0a693a2d09fe7e884c961dde6d37cdb67abad29df3594e43bf016bb288855')

package() {
	install -Dm755 "$srcdir/uptimed.initd" "$pkgdir/etc/init.d/uptimed"

	artix-appstream-generator uptimed openrc "${pkgdir}/usr/share/metainfo"
}
