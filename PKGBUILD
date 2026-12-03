# Maintainer: Dudemanguy <dudemanguy@artixlinux.org> 
# Contributer: Nathan Owens <ndowens@artixlinux.org> 
pkgname=dns-over-https-s6
pkgver=20261202
pkgrel=1
pkgdesc="s6-rc service scripts for dns-over-https"
arch=('any')
url="https://gitea.artixlinux.org/artix/s6-services"
groups=('s6-world')
provides=('init-dns-over-https')
conflicts=('init-dns-over-https')
depends=('dns-over-https' 's6-base')
makedepends=('artix-appstream-generator' 'git')
backup=('etc/s6/config/dns-over-https.conf')
_commit=22903adc87ffdd4774cc30c5da4b09889339670b
source=("git+https://gitea.artixlinux.org/artix/s6-services.git#commit=$_commit")
sha256sums=('7ed937d8bb15ab5d229d1843df54cd491156f0635f8299e6dba5f983abcb70c2')

package() {
    cd "${srcdir}"/s6-services
    sh install.sh "dns-over-https" "${pkgdir}"
    artix-appstream-generator dns-over-https s6 "${pkgdir}/usr/share/metainfo"
}
