# Maintainer: Dovloran <dovloran@artixlinux.org>

# Contributor: dreieck

_pkgname=lact-openrc
pkgname="${_pkgname}"
pkgver=20261203
pkgrel=2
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
sha256sums=('ff39b10cf1f11add77bd71219e5b64df99be107faca6033feeeb5a1f1f27fa36'
            '515a7ed2fea80da6994b44b8f4d37229e7d6c618ef156712b139b6936cb27f8d')

package() {
  install -D -v -m755 "${srcdir}/lact.openrc-init" "${pkgdir}/etc/init.d/lact"
  install -D -v -m644 "${srcdir}/org.artixlinux.services.openrc.lact.metainfo.xml" \
    "${pkgdir}/usr/share/metainfo/org.artixlinux.services.openrc.lact.metainfo.xml"
}
