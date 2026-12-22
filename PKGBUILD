# Maintainer: Frederik Schwan <freswa at archlinux dot org>
# Contributor: Dario Ostuni <dario.ostuni@gmail.com>

pkgname=wasmtime
pkgver=52.0.0
pkgrel=1
pkgdesc='Standalone JIT-style runtime for WebAssembly, using Cranelift'
arch=('x86_64')
url='https://github.com/bytecodealliance/wasmtime'
license=('Apache-2.0')
depends=('glibc' 'libgcc' 'zstd')
makedepends=('cargo' 'cmake' 'git')
options=('!lto')
source=(
  "git+https://github.com/bytecodealliance/wasmtime#commit=v${pkgver}"
  git+https://github.com/WebAssembly/testsuite
  git+https://github.com/WebAssembly/component-model
  git+https://github.com/WebAssembly/wasi-testsuite
)
b2sums=('49fef7a43d42de20fcb8d006f02b265196e1b71120f5702ca43dedef0290c576084300e79d3ff92b9d509b919a819c3727e394916f3262352b1b5f6d666e9a34'
        'SKIP'
        'SKIP'
        'SKIP')

# Use debug
export CARGO_PROFILE_RELEASE_DEBUG=2 CARGO_PROFILE_RELEASE_STRIP=false

# Use LTO
export CARGO_PROFILE_RELEASE_LTO=true CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1

prepare() {
  cd ${pkgname}
  git submodule init
  git submodule set-url tests/spec_testsuite "${srcdir}"/testsuite
  git submodule set-url tests/wasi-testsuite "${srcdir}"/wasi-testsuite
  git submodule set-url tests/component-model "${srcdir}"/component-model
  git -c protocol.file.allow=always -c protocol.allow=never submodule update
  cargo fetch --locked --target host-tuple
}

build() {
  cd ${pkgname}
  ZSTD_SYS_USE_PKG_CONFIG=1 cargo build --release --frozen
}

package() {
  cd ${pkgname}
  install -Dm755 target/release/${pkgname} "${pkgdir}"/usr/bin/$pkgname
}
