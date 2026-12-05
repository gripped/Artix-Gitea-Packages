# Maintainer: artoo <artoo@artixlinux.org>

pkgname=dnsmasq-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC dnsmasq init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/dnsmasq-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-dnsmasq')
depends=('openrc' 'dnsmasq')
makedepends=('artix-appstream-generator')
conflicts=('init-dnsmasq')
backup=('etc/conf.d/dnsmasq')
source=("dnsmasq."{initd,confd})
sha256sums=('bf50cc01e8268d267f3327333439b96ee529b88a8c209962504829247857142e'
            '400d3cd953ff5f93c04713be8e75fd984b65ee569a55b0dfaeb01734100099d6')

package() {
    install -Dm755 "${srcdir}"/dnsmasq.initd "${pkgdir}"/etc/init.d/dnsmasq
    install -Dm644 "${srcdir}"/dnsmasq.confd "${pkgdir}"/etc/conf.d/dnsmasq

    artix-appstream-generator dnsmasq openrc "${pkgdir}/usr/share/metainfo"
}
