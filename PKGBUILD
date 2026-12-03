# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>
# Contributor: Nathan <ndowens@artixlinux.org>
pkgname=vnstat-s6
pkgver=20261202
pkgrel=1
pkgdesc="s6-rc service scripts for vnstat"
arch=('any')
url="https://gitea.artixlinux.org/artix/s6-services"
groups=('s6-world')
provides=('init-vnstat')
conflicts=('init-vnstat')
depends=('vnstat' 's6-base')
makedepends=('artix-appstream-generator' 'git')
backup=('etc/s6/config/vnstat.conf')
_commit=22903adc87ffdd4774cc30c5da4b09889339670b
source=("git+https://gitea.artixlinux.org/artix/s6-services.git#commit=$_commit")
sha256sums=('7ed937d8bb15ab5d229d1843df54cd491156f0635f8299e6dba5f983abcb70c2')

package() {
    cd "${srcdir}"/s6-services
    sh install.sh "vnstat" "${pkgdir}"
    artix-appstream-generator vnstat s6 "${pkgdir}/usr/share/metainfo"
}
