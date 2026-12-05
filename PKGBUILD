# Maintainer: artoo <artoo@artixlinux.org>

pkgname=bluez-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC bluez init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/bluez-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-bluez')
depends=('bluez' 'openrc')
makedepends=('artix-appstream-generator')
conflicts=('init-bluez')
source=("bluetoothd.initd")
sha256sums=('b99147767d339b0d6707bbd8cd4da51e795835b7519e7d6d2fcf70dabcaeeb9a')

package() {
    install -Dm755 "${srcdir}"/bluetoothd.initd "${pkgdir}"/etc/init.d/bluetoothd

    artix-appstream-generator bluez openrc "${pkgdir}/usr/share/metainfo"
}
