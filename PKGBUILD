# Maintainer: artoo <artoo@artixlinux.org>

_alpm_tag=3.0

pkgname=cronie-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC cronie init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/cronie-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-cronie' 'init-cron')
depends=('openrc' 'cronie')
makedepends=('git' 'artix-appstream-generator')
conflicts=('fcron' 'init-cronie' 'init-cron')
backup=('etc/init.d/cronie')
source=("git+https://gitea.artixlinux.org/artix/alpm-hooks.git#tag=$_alpm_tag"
        'cronie.initd')
sha256sums=('9ac686c2d7caaf9bd96122db26c5b2af82a308dcbee331f3ce0b807ef5b800ee'
            '8e12a5edf14bb8411ddd00f35a26fc4b9538aa7706660ccef7bb36fe21282250')

package() {
    install -Dm755 "${srcdir}"/cronie.initd "${pkgdir}"/etc/init.d/cronie

    make -C "${srcdir}"/alpm-hooks DESTDIR="${pkgdir}" install_openrc_cronie

    artix-appstream-generator cronie openrc "${pkgdir}/usr/share/metainfo"
}
