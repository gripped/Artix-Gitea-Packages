# Maintainer: Dovloran <dovloran@artixlinux.org>

# Contributor: capezotte <capezotte@artixlinux.org>
# Contributor: ronin <https://auris.artixlinux.org/ronin>

pkgname=lact-dinit
pkgver=20261204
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
sha256sums=('c05fd064ae5b49a28717e0f25b320d98c2c3dd2c858b3d9ec31e33171eb0c396'
            'b56dd4cb6eb2eeb85e58293048f515ed6c595be74694ce3fa6576652924a373e'
            'cbdedecfec0fa606db5be1213943f6f3feb9dd7f4c5119b29c21a9af19646066')

package() {
    install -Dm644 "${srcdir}/lact" "${pkgdir}/etc/dinit.d/lact"
    install -Dm644 "${srcdir}/org.artixlinux.services.dinit.lact.metainfo.xml" \
        "${pkgdir}/usr/share/metainfo/org.artixlinux.services.dinit.lact.metainfo.xml"
    install -Dm644 "${srcdir}/LICENSE.BSD" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.BSD"
}
