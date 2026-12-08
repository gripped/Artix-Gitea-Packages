# Maintainer: Bruno Pagani <archange@archlinux.org>
# Maintainer: Daniel Bermond <dbermond@archlinux.org>

pkgname=igsc
pkgver=1.3.3
pkgrel=1
pkgdesc='Intel graphics system controller firmware update library'
arch=('x86_64')
url='https://github.com/intel/igsc/'
license=('Apache-2.0')
depends=(
    'glibc'
    'intel-metee'
    'systemd-libs')
makedepends=(
    'cmake'
    'systemd')
provides=('libigsc.so')
source=("https://github.com/intel/igsc/archive/V${pkgver}/${pkgname}-${pkgver}.tar.gz")
sha256sums=('21437abbf95d448068f0004bc2f30f02c0a81b6e57eb8e9792a91f501ecb662b')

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
