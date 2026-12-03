# Maintainer: Dovloran <dovloran@artixlinux.org>

# Contributor: capezotte
# Contributor: artist for Artix Linux

pkgname=qbittorrent-openrc
pkgver=20261203
pkgrel=1
pkgdesc="OpenRC qBittorrent client"
url="https://gitea.artixlinux.org/packages/qbittorrent-openrc"
arch=(any)
license=('GPL-3.0-or-later')
depends=(qbittorrent-nox openrc)
backup=('etc/conf.d/qbittorrent')
source=("qbittorrent-nox.initd"
        "qbittorrent-nox.confd"
        "org.artixlinux.services.openrc.qbittorrent.metainfo.xml")
sha256sums=()

package() {
    install -Dm644 "${srcdir}"/qbittorrent-nox.confd "${pkgdir}"/etc/conf.d/qbittorrent
    install -Dm755 "${srcdir}"/qbittorrent-nox.initd "${pkgdir}"/etc/init.d/qbittorrent
    install -Dm644 "${srcdir}"/org.artixlinux.services.openrc.qbittorrent.metainfo.xml \
        "${pkgdir}"/usr/share/metainfo/org.artixlinux.services.openrc.qbittorrent.metainfo.xml
}
