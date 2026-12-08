# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=webhook-openrc
pkgver=20261208
pkgrel=1
pkgdesc="${pkgname/-openrc/} OpenRC init"
arch=('any')
url='https://gitea.artixlinux.org/packages/webhook-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'webhook')
makedepends=('artix-appstream-generator')
provides=('init-webhook')
conflicts=('init-webhook')
source=("${pkgname/-openrc/}.initd")
sha256sums=('109d9b223cfd497301f46c73c30b485ad44e3af5c32ddddff5b20219bb851535')

package() {
  install -Dm755 "$srcdir/webhook.initd" "$pkgdir/etc/init.d/webhook"

  artix-appstream-generator webhook openrc "${pkgdir}/usr/share/metainfo"
}
