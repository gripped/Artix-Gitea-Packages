# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=syncthing-relaysrv-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC syncthing-relaysrv init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/syncthing-relaysrv-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'syncthing-relaysrv')
makedepends=('artix-appstream-generator')
provides=('init-syncthing-relaysrv')
conflicts=('init-syncthing-relaysrv')
backup=('etc/conf.d/strelaysrv')
source=('strelaysrv.'{initd,confd})
sha256sums=('9e9c5e7c84f092a7086e323c6a3ae07942edfb9157314d414b95dfe351087a05'
            '8ae5fb440478f93a9450a723249729b814056e9447b2ea8db1c32b9eb8ccee47')

package() {
  install -Dm755 "$srcdir"/strelaysrv.initd "$pkgdir"/etc/init.d/strelaysrv
  install -Dm644 "$srcdir"/strelaysrv.confd "$pkgdir"/etc/conf.d/strelaysrv

  artix-appstream-generator syncthing-relaysrv openrc "${pkgdir}/usr/share/metainfo"
}
