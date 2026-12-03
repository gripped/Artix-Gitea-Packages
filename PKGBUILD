# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>
# Contributor: Nathan <ndowens@artixlinux.org>
pkgname=docker-s6
pkgver=20261202
pkgrel=1
pkgdesc="s6-rc service scripts for docker"
arch=('any')
url="https://gitea.artixlinux.org/artix/s6-services"
groups=('s6-world')
provides=('init-docker')
conflicts=('init-docker')
depends=('containerd-s6' 'docker' 's6-base')
makedepends=('artix-appstream-generator' 'git')
backup=('etc/s6/config/docker.conf')
_commit=22903adc87ffdd4774cc30c5da4b09889339670b
source=("git+https://gitea.artixlinux.org/artix/s6-services.git#commit=$_commit")
sha256sums=('7ed937d8bb15ab5d229d1843df54cd491156f0635f8299e6dba5f983abcb70c2')

package() {
    cd "${srcdir}"/s6-services
    sh install.sh "docker" "${pkgdir}"
    artix-appstream-generator docker s6 "${pkgdir}/usr/share/metainfo"
}
