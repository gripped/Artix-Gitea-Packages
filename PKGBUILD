# Maintainer: Dovloran <dovloran@artixlinux.org>

# Contributor: capezotte
# Contributor: artist for Artix Linux

pkgname=qbittorrent-openrc
pkgver=20261204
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
sha256sums=('47fef760bd3f8fee707ac34dd37af31cc38e795d92d4d0a21390e73ccd644251'
            'b952c6ee869a2f056b93ce37c784c4a0f21d3f7c405c54b6917c6e7eb820d85f'
            '9fab76d0db9657bed757a74fb600d9d1a54b9ce3b22d1feb4be80aec0109ee76')

package() {
    install -Dm644 "${srcdir}"/qbittorrent-nox.confd "${pkgdir}"/etc/conf.d/qbittorrent
    install -Dm755 "${srcdir}"/qbittorrent-nox.initd "${pkgdir}"/etc/init.d/qbittorrent
    install -Dm644 "${srcdir}"/org.artixlinux.services.openrc.qbittorrent.metainfo.xml \
        "${pkgdir}"/usr/share/metainfo/org.artixlinux.services.openrc.qbittorrent.metainfo.xml
}
