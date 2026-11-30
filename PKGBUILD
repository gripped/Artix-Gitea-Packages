# Maintainer: Bruno Pagani <archange@archlinux.org>
# Maintainer: Daniel Bermond <dbermond@archlinux.org>

pkgname=igsc
pkgver=1.3.2
pkgrel=1
pkgdesc='Intel graphics system controller firmware update library'
arch=('x86_64')
url='https://github.com/intel/igsc/'
license=('Apache-2.0')
depends=(
    'glibc'
    'intel-metee')
makedepends=(
    'cmake')
provides=('libigsc.so')
source=("https://github.com/intel/igsc/archive/V${pkgver}/${pkgname}-${pkgver}.tar.gz")
sha256sums=('4b0c443ad3ce5037e844d9d3837538dae87f00ceb4c57222c662eec290b0be73')

build() {
    cmake -B build -S "${pkgname}-${pkgver}" \
        -G 'Unix Makefiles' \
        -DCMAKE_BUILD_TYPE='None '\
        -DCMAKE_INSTALL_PREFIX='/usr' \
        -DENABLE_WERROR='OFF' \
        -Wno-author
    cmake --build build
}

package() {
    DESTDIR="$pkgdir" cmake --install build
}
