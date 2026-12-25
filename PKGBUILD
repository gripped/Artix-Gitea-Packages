# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: Sam Stuewe <halosghost at archlinux dot info>

pkgname=hashcat
pkgver=8.1.0
pkgrel=2
epoch=1
pkgdesc='Multithreaded advanced password recovery utility'
url='https://hashcat.net/hashcat'
arch=('x86_64')
depends=(
  clang-libs
  minizip
  ocl-icd
  xxhash
  zlib
)
makedepends=(
  opencl-headers
  rust
)
provides=('libhashcat.so')
license=('MIT')
source=(
  https://hashcat.net/files/${pkgname}-${pkgver}.tar.gz{,.asc}
)
sha512sums=('0d5a553227f32c9954e7d52e1bcc1c3dc56c84df093c5daef0ef13169fcde99b501abb6d26000998bc5ff53fea285f0c618868d30b0bfc801302947a4bdeaafb'
            'SKIP')
validpgpkeys=('A70833229D040B4199CC00523C17DA8B8A16544F') # Hashcat signing key <signing@hashcat.net>

prepare() {
  cd ${pkgname}-${pkgver}
  sed -ri 's!^(HASHCAT_ROOT=).*!\1\"/usr/bin\"!' extra/tab_completion/${pkgname}.sh
}

build() {
  cd ${pkgname}-${pkgver}
  rm -rf deps/{OpenCL-Headers,xxHash}
  export CFLAGS+=" ${CPPFLAGS}"
  export CXXFLAGS+=" ${CPPFLAGS}"
  make \
    PREFIX=/usr \
    SHARED=1 \
    MAINTAINER_MODE=1 \
    USE_SYSTEM_XXHASH=1 \
    USE_SYSTEM_OPENCL=1 \
    USE_SYSTEM_ZLIB=1 \
    IS_AARCH64=$([[ $CARCH == aarch64 ]] && echo 1 || echo 0)
}

package() {
  cd ${pkgname}-${pkgver}
  make \
    DESTDIR="${pkgdir}" \
    PREFIX=/usr \
    SHARED=1 \
    MAINTAINER_MODE=1 \
    USE_SYSTEM_XXHASH=1 \
    USE_SYSTEM_OPENCL=1 \
    USE_SYSTEM_ZLIB=1 \
    IS_AARCH64=$([[ $CARCH == aarch64 ]] && echo 1 || echo 0) \
    install
  install -Dm 644 extra/tab_completion/${pkgname}.sh "${pkgdir}/usr/share/bash-completion/completions/${pkgname}"
  install -Dm 644 docs/license.txt -t "${pkgdir}/usr/share/licenses/${pkgname}"
}

# vim: ts=2 sw=2 et:
