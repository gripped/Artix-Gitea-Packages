# Maintainer: artoo <artoo@artixlinux.org>

pkgname=postfix-openrc
pkgver=20261206
pkgrel=1
pkgdesc="OpenRC postfix init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/postfix-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-postfix')
depends=('openrc' 'postfix')
makedepends=('artix-appstream-generator')
conflicts=('init-postfix')
source=("postfix.initd")
sha256sums=('cea6c685c6a8f933cbcc0db80cf59b896b1c619863d2c8a8cd4faedbe2704962')

package() {
	install -Dm755 "$srcdir"/postfix.initd "$pkgdir"/etc/init.d/postfix

	artix-appstream-generator postfix openrc "${pkgdir}/usr/share/metainfo"
}
