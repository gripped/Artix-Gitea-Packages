# Maintainer: artoo <artoo@artixlinux.org>

_alpm_tag=3.0

pkgname=dbus-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC dbus init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/dbus-openrc'
license=('GPL-2.0-or-later')
depends=(
    'dbus'
    'openrc'
)
makedepends=(
    'git'
    'artix-appstream-generator'
)
provides=(
    'init-dbus'
    'init-user-dbus'
)
conflicts=(
    'init-dbus'
    'init-user-dbus'
)
source=(
    "git+https://gitea.artixlinux.org/artix/alpm-hooks.git#tag=$_alpm_tag"
    dbus{,.user}.initd
    '80-dbus'
)
sha256sums=('9ac686c2d7caaf9bd96122db26c5b2af82a308dcbee331f3ce0b807ef5b800ee'
            '3801358d1fe65db3711851c4a2d7c491c8750c899d8effdf37eb64d34683e91b'
            '986fc9a81aa5381d9009be9ca0ea98b473b1d4834ff1c832d5cb5ff347d4de7b'
            'bf25148ef002d25695571c02487776a583d6b0d3e1e0aa4de3f44a51e213b3a6')

package() {
    install -Dm755 "${srcdir}"/dbus.initd "${pkgdir}"/etc/init.d/dbus

    install -d "${pkgdir}"/etc/runlevels/default
    ln -sf /etc/init.d/dbus "${pkgdir}"/etc/runlevels/default/dbus

    install -Dm755 "${srcdir}"/dbus.user.initd "${pkgdir}"/etc/user/init.d/dbus

    install -Dm755 "${srcdir}"/80-dbus "${pkgdir}"/etc/X11/xinit/xinitrc.d/80-dbus.sh

    make -C "${srcdir}"/alpm-hooks DESTDIR="${pkgdir}" install_openrc_dbus

    artix-appstream-generator dbus openrc "${pkgdir}/usr/share/metainfo"
}
