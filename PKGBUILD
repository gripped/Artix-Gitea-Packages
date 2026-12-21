# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: kpcyrd <kpcyrd[at]archlinux[dot]org>

pkgname=libcrypto-awslc
_pkgname=aws-lc
pkgver=5.19.0
pkgrel=1
pkgdesc='General-purpose cryptographic library maintained by the AWS Cryptography team'
url='https://github.com/aws/aws-lc'
arch=('x86_64')
license=('Apache-2.0 OR ISC')
depends=(
  'glibc'
)
makedepends=(
  'cmake'
  'go'
  'libunwind'
  'ninja'
  'perl'
  'rust-bindgen'
)
provides=(
  'aws-lc'
  'libcrypto-awslc.so'
)
source=("${_pkgname}-${pkgver}.tar.gz::https://github.com/aws/aws-lc/archive/refs/tags/v${pkgver}.tar.gz")
sha256sums=('c11806b5b53c781916d31e1e966ba68ee76d5c3ec30e0b11fab25702736a2929')
b2sums=('2cd3af545f66da514d9619c1dab564df9aa12bb09fb0b4e355e362b0590bb9d7c280dadaa4be7c08e46d1820bee8aff9b73366c7dc054babcf3e1a0accf49120')

run_cmake() {
  # We need to call cmake twice due to BORINGSSL_PREFIX requirements
  build_dir="${1}"
  shift
  cmake -GNinja -B "${build_dir}" \
    -DCMAKE_BUILD_TYPE=None \
    -DBUILD_SHARED_LIBS=ON \
    -DGENERATE_RUST_BINDINGS=ON \
    -DENABLE_DIST_PKG=ON \
    -DENABLE_DIST_PKG_OPENSSL_SHIM=OFF \
    -DBUILD_LIBSSL=OFF \
    -DBUILD_TOOL=OFF \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_SHARED_LINKER_FLAGS="${LDFLAGS}" \
    "$@"
}

prepare() {
  cd "${_pkgname}-${pkgver}"
  # Prepare for BORINGSSL_PREFIX
  run_cmake build-unprefixed \
    -DBUILD_SHARED_LIBS=OFF
}

build() {
  cd "${_pkgname}-${pkgver}"
  ninja -C build-unprefixed

  # Setup BORINGSSL_PREFIX
  echo Generating awslc symbol list
  go run util/read_symbols.go \
    build-unprefixed/crypto/libcrypto-awslc.a \
    > aws-lc-symbols.txt
  run_cmake build \
    -DBUILD_SHARED_LIBS=ON \
    -DENABLE_SYMBOL_VERSIONING=OFF \
    -DBORINGSSL_PREFIX=aws_lc \
    -DBORINGSSL_PREFIX_SYMBOLS="$PWD/aws-lc-symbols.txt" \

  ninja -C build
}

package() {
  cd "${_pkgname}-${pkgver}"
  DESTDIR="${pkgdir}" ninja -C build install

  # This is a workaround for aws-lc-sys incorrectly using -lcrypto,
  # regardless of what pkg-config says
  # https://github.com/aws/aws-lc-rs/issues/1327
  install -d "${pkgdir}/usr/lib/aws-lc/"
  for lib in libcrypto{,-awslc}.so; do
    ln -s ../libcrypto-awslc.so "${pkgdir}/usr/lib/aws-lc/${lib}"
  done
  sed -i 's|^libdir=${prefix}/lib$|libdir=${prefix}/lib/aws-lc|' \
    "${pkgdir}/usr/lib/pkgconfig"/*.pc

  install -Dm 644 LICENSE -t "${pkgdir}/usr/share/licenses/${pkgname}"
}

# vim: ts=2 sw=2 et:
