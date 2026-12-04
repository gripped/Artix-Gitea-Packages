# Maintainer: Dovloran <dovloran@artixlinux.org>

# Contributor: capezotte
# Contributor: artist for Artix Linux

pkgname=qbittorrent-openrc
pkgver=20261204
pkgrel=2
pkgdesc="OpenRC qBittorrent client"
url="https://gitea.artixlinux.org/packages/qbittorrent-openrc"
arch=(any)
license=('GPL-3.0-or-later')
depends=(qbittorrent-nox openrc)
backup=('etc/conf.d/qbittorrent')
source=("qbittorrent-nox.initd"
        "qbittorrent-nox.confd"
        "org.artixlinux.services.openrc.qbittorrent.metainfo.xml")
sha256sums=('8b738fd20f479452fab824be1378a34f9e35f9101f195cad7ddd07c97d1b3413'
            '5571a2e20b3ae19372d4ebbcced1d64b0b61517599b18357272c4db380ec1223'
            '9fab76d0db9657bed757a74fb600d9d1a54b9ce3b22d1feb4be80aec0109ee76')

package() {
    install -Dm644 "${srcdir}"/qbittorrent-nox.confd "${pkgdir}"/etc/conf.d/qbittorrent
    install -Dm755 "${srcdir}"/qbittorrent-nox.initd "${pkgdir}"/etc/init.d/qbittorrent
    install -Dm644 "${srcdir}"/org.artixlinux.services.openrc.qbittorrent.metainfo.xml \
        "${pkgdir}"/usr/share/metainfo/org.artixlinux.services.openrc.qbittorrent.metainfo.xml
}
