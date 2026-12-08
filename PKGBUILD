# Maintainer: artoo <artoo@artixlinux.org>

pkgname=elogind-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC elogind init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/elogind-openrc'
license=('GPL-2.0-or-later')
depends=('elogind' 'dbus-openrc')
makedepends=('artix-appstream-generator')
provides=('init-logind' 'init-elogind')
conflicts=('init-logind' 'init-elogind')
source=("elogind.sv.initd")
sha256sums=('b4097e85f81f37d8529eb57563813e94b7c7afb9931d892907d805093187761b')

package() {
    install -Dm755 "${srcdir}"/elogind.sv.initd "${pkgdir}"/etc/init.d/elogind

    install -d "${pkgdir}"/etc/runlevels/boot
    ln -sf /etc/init.d/elogind "${pkgdir}"/etc/runlevels/boot/elogind

    artix-appstream-generator elogind openrc "${pkgdir}/usr/share/metainfo"
}
