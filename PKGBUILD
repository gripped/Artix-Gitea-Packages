# Maintainer: artoo <artoo@artixlinux.org>

pkgname=lightdm-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC lightdm init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/lightdm-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-displaymanager')
depends=('lightdm' 'openrc')
makedepends=('artix-appstream-generator')
conflicts=('init-displaymanager')
source=("lightdm.initd")
sha256sums=('a33a505b49088a5d5c8388da03c826e40699694fcbfd22775b15a957a07880dc')

package() {
    install -Dm755 "$srcdir/lightdm.initd" "$pkgdir/etc/init.d/lightdm"

    artix-appstream-generator lightdm openrc "${pkgdir}/usr/share/metainfo"
}
