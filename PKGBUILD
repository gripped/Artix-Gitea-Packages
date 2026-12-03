# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>
pkgname=networkmanager-s6
pkgver=20261202
pkgrel=1
pkgdesc="s6-rc service scripts for networkmanager"
arch=('any')
url="https://gitea.artixlinux.org/artix/s6-services"
groups=('s6-world')
provides=('init-networkmanager')
conflicts=('init-networkmanager')
depends=('networkmanager' 'logind-s6' 's6-base')
makedepends=('artix-appstream-generator' 'git')
backup=('etc/s6/config/networkmanager.conf')
_commit=cfb21bb655f2c397d0d28236df2b9cd52e68206d
source=("git+https://gitea.artixlinux.org/artix/s6-services.git#commit=$_commit")
sha256sums=('6ac488fe76b1b5d38ff62ef62e241a0747db8dfceb4523ed433d12e316e863e0')

package() {
    cd "${srcdir}"/s6-services
    sh install.sh "networkmanager" "${pkgdir}"
    artix-appstream-generator networkmanager s6 "${pkgdir}/usr/share/metainfo"
}
