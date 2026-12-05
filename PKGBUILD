# Maintainer: artoo <artoo@artixlinux.org>

pkgname=fuse-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC fuse init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/fuse-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-fuse')
depends=('openrc' 'fuse')
makedepends=('artix-appstream-generator')
conflicts=('init-fuse')
source=("fuse.initd")
sha256sums=('294ac5f4d08cab106c42529cb10717a61a8b7158a1f429094f8543f13678ee9f')

package(){
	install -Dm755 "${srcdir}"/fuse.initd "${pkgdir}"/etc/init.d/fuse

	artix-appstream-generator fuse openrc "${pkgdir}/usr/share/metainfo"
}
