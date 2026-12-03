# Maintainer: Dovloran <dovloran@artixlinux.org>
# Maintainer: capezotte <capezotte@artixlinux.org>

# Contributor: ronin <https://auris.artixlinux.org/ronin>

pkgname=lact-dinit
pkgver=20261203
pkgrel=1
pkgdesc='dinit init script for lact'
arch=('any')
url='https://gitea.artixlinux.org/packages/lact-dinit'
license=('GPL-3.0-or-later AND BSD-2-Clause')
depends=('lact' 'dinit' 'dinit-base')
conflicts=('init-lact')
provides=('init-lact')
source=('lact'
        'org.artixlinux.services.dinit.lact.metainfo.xml'
        'LICENSE.BSD')
sha256sums=()

package() {
    install -Dm644 "${srcdir}/lact" "${pkgdir}/etc/dinit.d/lact"
    install -Dm644 "${srcdir}/org.artixlinux.services.dinit.lact.metainfo.xml" \
        "${pkgdir}/usr/share/metainfo/org.artixlinux.services.dinit.lact.metainfo.xml"
    install -Dm644 "${srcdir}/LICENSE.BSD" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.BSD"
}
