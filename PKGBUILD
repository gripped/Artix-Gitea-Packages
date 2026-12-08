# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=radicale-openrc
pkgver=20261208
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/radicale-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'radicale')
makedepends=('artix-appstream-generator')
provides=('init-radicale')
conflicts=('init-radicale')
source=("${pkgname/-openrc/}.initd")
sha256sums=('a04ee36d917e3062ddef74d50a9568f482f74e13a57ec817337b54442495ed56')

package() {
  install -Dm755 "$srcdir/radicale.initd" "$pkgdir/etc/init.d/radicale"

  artix-appstream-generator radicale openrc "${pkgdir}/usr/share/metainfo"
}
