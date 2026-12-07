# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=mopidy-openrc
pkgver=20261207
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/mopidy-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'mopidy')
makedepends=('artix-appstream-generator')
provides=('init-mopidy')
conflicts=('init-mopidy')
backup=('etc/conf.d/mopidy')
source=("${pkgname/-openrc/}.initd"
	"${pkgname/-openrc/}.confd")
sha256sums=('93c6339920deb46e26c3a8039f747f49721a4b99a123618d95cdf59de0b75a66'
            '8f5d00a3865e6b7a2596010ebdbd4adf5ec06cf9f823693d4cfba0fa4f04c28e')

package() {
	install -Dm755 "$srcdir/mopidy.initd" "$pkgdir/etc/init.d/mopidy"
	install -Dm644 "$srcdir/mopidy.confd" "$pkgdir/etc/conf.d/mopidy"

	artix-appstream-generator mopidy openrc "${pkgdir}/usr/share/metainfo"
}

