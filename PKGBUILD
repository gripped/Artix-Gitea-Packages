# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=coturn-openrc
pkgver=20261207
pkgrel=1
pkgdesc="${pkgname/-openrc//} OpenRC init"
arch=('any')
url="https://gitea.artixlinux.org/packages/coturn-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
makedepends=('artix-appstream-generator')
depends=('openrc' 'coturn')
provides=('init-coturn')
conflicts=('init-coturn')
source=("coturn.initd")
sha256sums=('65af98f781d24e1df8e038fb4157a6fff3936c892dbf9f62a23061d12a99d43f')

package() {
	install -Dm755 "$srcdir/coturn.initd" "$pkgdir/etc/init.d/coturn"

	artix-appstream-generator coturn openrc "${pkgdir}/usr/share/metainfo"
}
