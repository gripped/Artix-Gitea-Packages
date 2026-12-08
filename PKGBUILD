# Maintainer: artoo <artoo@artixlinux.org>

pkgname=iwd-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC iwd init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/iwd-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'iwd')
makedepends=('artix-appstream-generator')
provides=('init-iwd')
conflicts=('init-iwd')
source=("iwd.initd")
sha256sums=('e438d783d8cf99df1bfde44424c9d6a41448033b62486f033c368e9359c25619')

package() {
	install -Dm755 "$srcdir/iwd.initd" "$pkgdir/etc/init.d/iwd"

	artix-appstream-generator iwd openrc "${pkgdir}/usr/share/metainfo"
}
