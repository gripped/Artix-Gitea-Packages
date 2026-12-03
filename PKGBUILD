# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>
# Contributor: Nathan <ndowens@artixlinux.org>
pkgname=chrony-s6
pkgver=20261202
pkgrel=1
pkgdesc="s6-rc service scripts for chrony"
arch=('any')
url="https://gitea.artixlinux.org/artix/s6-services"
groups=('s6-world')
provides=('init-chrony')
conflicts=('init-chrony')
depends=('chrony' 's6-base')
makedepends=('artix-appstream-generator' 'git')
backup=('etc/s6/config/chrony.conf')
_commit=cce58829fcb5b466563749ffd7038719be0c3328
source=("git+https://gitea.artixlinux.org/artix/s6-services.git#commit=$_commit")
sha256sums=('40b264fb9b639dfd215ad4c1d4c2bcfe670c0b66fbc6b9b13182a559a2412c58')

package() {
    cd "${srcdir}"/s6-services
    sh install.sh "chrony" "${pkgdir}"
    artix-appstream-generator chrony s6 "${pkgdir}/usr/share/metainfo"
}
