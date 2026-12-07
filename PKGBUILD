# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=udpxy-openrc
pkgver=20261207
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/udpxy-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'udpxy')
makedepends=('artix-appstream-generator')
provides=('init-udpxy')
conflicts=('init-udpxy')
source=("${pkgname/-openrc/}.initd")
sha256sums=('d4321636be4b1fe138b700f496082261cc44a745276d7f0ccaa656a7912a9068')

package() {
  install -Dm755 "$srcdir/udpxy.initd" "$pkgdir/etc/init.d/udpxy"

  artix-appstream-generator udpxy openrc "${pkgdir}/usr/share/metainfo"
}
