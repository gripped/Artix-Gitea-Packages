# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Zanny <lordzanny@gmail.com>
# Contributor: Ivan Shapovalov <intelfx@intelfx.name>

pkgname=clinfo
pkgver=3.1.26.09.26
pkgrel=1
pkgdesc="Simple OpenCL application that enumerates all available platform and device properties"
arch=(x86_64)
url="https://github.com/Oblomov/clinfo"
license=('custom:Public Domain')
depends=(opencl-icd-loader)
makedepends=(opencl-headers)
source=(${url}/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=('e944132329c6613b686ba0fcd373b15ebb553c367a01a734af8519ddb095c01f')

build() {
  cd ${pkgname}-${pkgver}
  make
}

package() {
  cd ${pkgname}-${pkgver}
  install -Dm755 clinfo -t "${pkgdir}"/usr/bin/
  install -Dm644 LICENSE -t "${pkgdir}"/usr/share/licenses/${pkgname}
  install -Dm644 man1/clinfo.1 -t "${pkgdir}"/usr/share/man/man1/
}
