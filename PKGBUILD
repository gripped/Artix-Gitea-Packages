# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>

pkgname=librice
pkgver=0.4.3
pkgrel=1
pkgdesc="Sans-IO implementation of ICE (RFC8445) in Rust"
url="https://github.com/ystreet/librice"
arch=(x86_64)
license=("Apache-2.0 OR MIT")
depends=(
  glibc
  libgcc
  openssl
)
makedepends=(
  cargo-c
  git
  rust
  rust-bindgen
)
options=(!lto)
source=(
  "git+$url#tag=v$pkgver"
)
b2sums=('606e5f409bb4e186f2170d80c33f894f12aed954c581a295ddef1388fad411bb69ca2a2b7eb4b7fa1ea7f415354f64fd379b91feb5111788a539608c719814e8')

# Use debug
export CARGO_PROFILE_RELEASE_DEBUG=2 CARGO_PROFILE_RELEASE_STRIP=false

# Use LTO
export CARGO_PROFILE_RELEASE_LTO=true CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1

# Vendoring
export OPENSSL_NO_VENDOR=1

_cargo_c_options=(
  --frozen
  --library-type cdylib
  --prefix /usr
  --release
  --workspace
)

prepare() {
  cd librice
  cargo fetch --locked --target host-tuple
}

build() {
  cd librice
  cargo cbuild "${_cargo_c_options[@]}"
}

package() {
  cd librice
  cargo cinstall "${_cargo_c_options[@]}" --destdir "$pkgdir"
  install -Dm644 LICENSE-MIT -t "$pkgdir/usr/share/licenses/$pkgname"
}

# vim:set sw=2 sts=-1 et:
