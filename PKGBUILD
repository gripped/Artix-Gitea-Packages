# Maintainer: artoo <artoo@artixlinux.org>

pkgname=gdm-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC gdm init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/gdm-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-displaymanager')
depends=('gdm' 'openrc')
makedepends=('artix-appstream-generator')
conflicts=('init-displaymanager')
source=("gdm.initd")
sha256sums=('b46bb53bf9eb0c8d292133216af3c451060e8acc278e837d2bb5a58d548baec0')

package() {
    install -Dm755 "$srcdir/gdm.initd" "$pkgdir/etc/init.d/gdm"

    artix-appstream-generator gdm openrc "${pkgdir}/usr/share/metainfo"
}
