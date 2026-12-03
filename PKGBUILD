# Maintainer: Dovloran <dovloran@artixlinux.org>

# Contributor: dreieck

_pkgname=lact-openrc
pkgname="${_pkgname}"
pkgver=20261203
pkgrel=1
pkgdesc='OpenRC init script for lact.'
url="https://github.com/ilya-zlobintsev/LACT"
license=('GPL-3.0-or-later')
arch=('any')
depends=(
  'lact'
  'openrc'
)
backup=('etc/init.d/lact')
install='lact-openrc.install'
options=('!emptydirs')
source=(
  'lact.openrc-init'
  'org.artixlinux.services.openrc.lact.metainfo.xml'
)
sha256sums=('eebc8a5b2c459c7c62f29b4e025286ba43aea9a6a3192bc6678cb59ad9f8e61e'
            '515a7ed2fea80da6994b44b8f4d37229e7d6c618ef156712b139b6936cb27f8d')

package() {
  install -D -v -m755 "${srcdir}/lact.openrc-init" "${pkgdir}/etc/init.d/lact"
  install -D -v -m644 "${srcdir}/org.artixlinux.services.openrc.lact.metainfo.xml" \
    "${pkgdir}/usr/share/metainfo/org.artixlinux.services.openrc.lact.metainfo.xml"
}
