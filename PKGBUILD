# Maintainer: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>
# Contributor: Rafli Akmal <rafliakmaltejakusuma@gmail.com>

pkgname=docker-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC docker init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/docker-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
depends=('containerd-openrc' 'docker')
provides=('init-docker')
makedepends=('artix-appstream-generator')
conflicts=('init-docker')
backup=('etc/conf.d/docker')
source=("docker.confd"
        "docker.initd")
sha256sums=('3f661c0032dda93d448f138308b1d70b35ef9297bc43816891bbcd1ab5d7cc5e'
            '17e5e181d6f36d33bd067f124159654ac53214dda60bea50b697923ad9f39055')

package() {
     install -Dm755 "$srcdir/docker.initd" "$pkgdir/etc/init.d/docker"
     install -Dm644 "$srcdir/docker.confd" "$pkgdir/etc/conf.d/docker"

     artix-appstream-generator docker openrc "${pkgdir}/usr/share/metainfo"
}
