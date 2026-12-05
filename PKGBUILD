# Maintainer: Nathan Owens <ndowens @ artixlinux.org>

pkgname=colord-openrc
pkgver=20261205
pkgrel=1
arch=('any')
pkgdesc="Colord openrc init script"
url="https://gitea.artixlinux.org/artixlinux/packages-openrc"
license=('GPL-2.0-or-later')
conflicts=('systemd-svsvcompat' 'init-colord')
provides=('init-colord')
groups=('openrc-world')
depends=('openrc' 'colord')
makedepends=('artix-appstream-generator')
source=('colord.initd')
sha256sums=('7bc342ad01d52c03d05d1572662c8f37b5ce7c93aab91739976f26b29430cadb')

package() {
  install -Dm755 "$srcdir/colord.initd" "$pkgdir/etc/init.d/colord"

  artix-appstream-generator colord openrc "${pkgdir}/usr/share/metainfo"
}

