# Maintainer: Nathan Owens <ndowens@artixlinux.org>

pkgname=spotifyd-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC script for spotifyd"
arch=('any')
url='https://gitea.artixlinux.org/packages/spotifyd-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'spotifyd')
makedepends=('artix-appstream-generator')
provides=('init-spotifyd')
conflicts=('init-spotifyd')
source=('spotifyd')
b2sums=('502fa16d4ddff7cda201d9413519b520c5628dfe19f56c4ab75edeff4840f8722fedca1b6898ca46f374f1eac79ee853d965b80022cccad0e4dbc701a661df12')

package() {
  install -Dm755 "$srcdir"/spotifyd -t "$pkgdir"/etc/init.d/

  artix-appstream-generator spotifyd openrc "${pkgdir}/usr/share/metainfo"
}

# vim:set ts=2 sw=2 et:
