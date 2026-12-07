# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=minio-openrc
pkgver=20261207
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/minio-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'minio')
makedepends=('artix-appstream-generator')
provides=('init-minio')
conflicts=('init-minio')
backup=("etc/conf.d/${pkgname/-openrc/}")
source=("${pkgname/-openrc/}.initd"
	"${pkgname/-openrc/}.confd")
sha256sums=('caaa30e4941ace881dc68f26634a685eb12d3c7ca13f151fae96a4ac704a9bc3'
            '06ef74dd3d7ae9f670a205ccf12506322052c749080431f85c277766884a6215')

package() {
	install -Dm755 "$srcdir/minio.initd" "$pkgdir/etc/init.d/minio"
	install -Dm644 "$srcdir/minio.confd" "$pkgdir/etc/conf.d/minio"

	artix-appstream-generator minio openrc "${pkgdir}/usr/share/metainfo"
}

