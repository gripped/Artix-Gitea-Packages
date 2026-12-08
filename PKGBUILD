# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=xl2tpd-openrc
pkgver=20261208
pkgrel=1
pkgdesc="openrc script for xl2tpd"
arch=('any')
url='https://gitea.artixlinux.org/packages/xl2tpd-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'xl2tpd')
makedepends=('artix-appstream-generator')
provides=('init-xl2tpd')
conflicts=('init-xl2tpd')
source=('xl2tpd.initd')
b2sums=('5ec046542d59bbc80a4e1b7f98c97ae59fe9e06b87f12827388ede578846ce8ad8248df61495bbb9dd0c8662bb539068d9e155860a631c931de6e1d8a8efa66b')

package() {
  install -Dm755 "$srcdir"/xl2tpd.initd "$pkgdir"/etc/init.d/xl2tpd

  artix-appstream-generator xl2tpd openrc "${pkgdir}/usr/share/metainfo"
}

# vim:set ts=2 sw=2 et:
