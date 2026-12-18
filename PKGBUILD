# Maintainer: AndyRTR <andyrtr@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>

pkgname=xf86-input-elographics
pkgver=1.5.0
pkgrel=2
pkgdesc="X.org Elographics TouchScreen input driver"
arch=(x86_64)
license=('MIT')
url="https://gitlab.freedesktop.org/xorg/driver/xf86-input-elographics"
depends=('glibc')
makedepends=('xorg-server-devel' 'X-ABI-XINPUT_VERSION=26.0' 'xorgproto')
conflicts=('xorg-server<21.1.1' 'X-ABI-XINPUT_VERSION<26' 'X-ABI-XINPUT_VERSION>=27')
replaces=(${pkgname//xf86/xlibre})
source=(https://xorg.freedesktop.org/releases/individual/driver/${pkgname}-${pkgver}.tar.xz{,.sig})
sha512sums=('6d0be1d18f40cd3cca5ec16051425cf51cc7026f31874e3ab03e1ac71a0c6ca38a832e9e36806539e3ccf728e61bd8c07343adf6bd09463eaec6c6d36f3a108c'
            'SKIP')
#validpgpkeys=('3BB639E56F861FA2E86505690FDD682D974CA72A') # "Matt Turner <mattst88@gmail.com>" # key got revoked
validpgpkeys=('3AB285232C46AE43D8E192F4DAB0F78EA6E7E2D2') # "Alan Coopersmith <alan.coopersmith@oracle.com>"

build() {
  cd ${pkgname}-${pkgver}
  ./configure --prefix=/usr
  make
}

package() {
  cd ${pkgname}-${pkgver}
  make DESTDIR="${pkgdir}" install

  install -Dm 644 COPYING -t "${pkgdir}"/usr/share/licenses/${pkgname}/
}
