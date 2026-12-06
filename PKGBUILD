# Maintainer: artoo <artoo@artixlinux.org>

pkgname=samba-openrc
pkgver=20261206
pkgrel=1
pkgdesc="OpenRC samba init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/samba-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-samba')
depends=('openrc' 'samba')
makedepends=('artix-appstream-generator')
conflicts=('init-samba')
backup=('etc/conf.d/smb')
source=("smb".{confd,initd})
sha256sums=('a9fd496321491623113e6a275c7df95b511172917a9d9deca30cda6bfa6bbb98'
            '981c963a9dcf54ffe75d8b1844c924912049d958bb13887545d4a37c3e867d0a')

package() {
	install -Dm755 "$srcdir"/smb.initd "$pkgdir"/etc/init.d/smb
	install -Dm644 "$srcdir"/smb.confd "$pkgdir"/etc/conf.d/smb

	artix-appstream-generator samba openrc "${pkgdir}/usr/share/metainfo"
}
