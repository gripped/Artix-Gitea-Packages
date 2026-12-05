# Maintainer: artoo <artoo@artixlinux.org>

pkgname=avahi-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC avahi init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/avahi-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
provides=('init-avahi')
depends=('avahi' 'openrc')
makedepends=('artix-appstream-generator')
conflicts=('init-avahi')
source=('avahi-daemon.initd'
        'avahi-dnsconfd.initd'
        'autoipd-openrc.sh')
sha256sums=('0e6513b19d79edfe8d3a124e15fe48ee3cfa073fa93971c2265d82c4df7caa10'
            'a359e718f6c0be654ded4f27e2215067564358d43e17d9a99d5d65c8379eb815'
            '064a4cedc00f67e93a6f2ef99489e2614305a673a75a2135010283e99da6d6bf')

package() {
	install -Dm755 "${srcdir}"/avahi-daemon.initd   "${pkgdir}"/etc/init.d/avahi-daemon
	install -Dm755 "${srcdir}"/avahi-dnsconfd.initd "${pkgdir}"/etc/init.d/avahi-dnsconfd

	install -Dm755 autoipd-openrc.sh "${pkgdir}"/usr/lib/netifrc/net/autoipd.sh

	artix-appstream-generator avahi openrc "${pkgdir}/usr/share/metainfo"
}
