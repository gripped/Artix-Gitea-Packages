# Maintainer: artoo <artoo@artixlinux.org>
# Maintainer: nous <nous@artixlinux.org>

pkgname=gitea-openrc
pkgver=20261205
pkgrel=1
pkgdesc="OpenRC Gitea init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/gitea-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
depends=('openrc' 'gitea')
makedepends=('artix-appstream-generator')
provides=('init-gitea')
conflicts=('init-gitea')
backup=('etc/conf.d/gitea')
source=("gitea.confd"
        "gitea.initd")
sha256sums=('1ae952b4401b88d495106bb3d31314376ec3283e3a15d03405abda1af00397a0'
            '4d88928af6d78aed295585705facd2121ccd913ead0e93c44bf2a378debf1042')

package() {
  install -Dm0644 "${srcdir}"/gitea.confd "${pkgdir}"/etc/conf.d/gitea
  install -Dm0755 "${srcdir}"/gitea.initd "${pkgdir}"/etc/init.d/gitea

  artix-appstream-generator gitea openrc "${pkgdir}/usr/share/metainfo"
}
