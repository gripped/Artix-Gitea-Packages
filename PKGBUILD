# Maintainer: artoo <artoo@artixlinux.org>

pkgname=openssh-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC openssh init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/openssh-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-openssh')
depends=('openrc' 'openssh')
makedepends=('artix-appstream-generator')
conflicts=('init-openssh')
backup=('etc/conf.d/sshd')
source=("sshd.confd"
        "sshd.initd"
        'ssh-agent.initd')
sha256sums=('15ab26fa1bdad70a5e033eff411539b261dcde9abb0a07564fde7f87c4db2fe7'
            '28a75ccfcfa849546eab1e3fce7c3548b72b7b32949c72a2463b05558311b1e7'
            '3fc84e3cf7c1b43b28c9f5474c0c41639f2d2d78ecbdcbd3500308f1fa965806')

package() {
    install -Dm755 "${srcdir}"/sshd.initd "${pkgdir}"/etc/init.d/sshd
    install -Dm644 "${srcdir}"/sshd.confd "${pkgdir}"/etc/conf.d/sshd

    install -Dm755 "${srcdir}"/ssh-agent.initd "${pkgdir}"/etc/user/init.d/ssh-agent

    artix-appstream-generator openssh openrc "${pkgdir}/usr/share/metainfo"
}
