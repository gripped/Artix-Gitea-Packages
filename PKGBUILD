# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=atftp-openrc
pkgver=20261206
pkgrel=1
pkgdesc="OpenRC script for atftp"
arch=('any')
url="https://gitea.artixlinux.org/packages/atftp-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-atftp')
depends=('openrc' 'atftp')
makedepends=('artix-appstream-generator')
conflicts=('init-atftp')
source=("atftp.initd")
sha256sums=('ca54e7b92db76df23cd82de921353ddd111f767ec06fafd252f43b93526a0b06')

package() {
	install -Dm755 "$srcdir/atftp.initd" "$pkgdir/etc/init.d/atftp"

	artix-appstream-generator atftp openrc "${pkgdir}/usr/share/metainfo"
}
