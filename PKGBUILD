# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=libetebase
pkgver=0.6.0
pkgrel=1
pkgdesc='Etebase C library'
arch=(x86_64)
url='https://github.com/etesync/libetebase'
license=(BSD-3-Clause)
depends=(
  glibc
  libgcc
  libsodium
  openssl
)
makedepends=(
  git
  rust
)
source=(
  git+https://github.com/etesync/libetebase#tag=v$pkgver
)
sha256sums=('584608693f22a8c56bcac31e82d8410ee7c5e3056e0450fea7226b728936fe72')

prepare() {
  cd $pkgname
  cargo fetch --locked --target "$(rustc --print host-tuple)"
}

build() {
  cd $pkgname
  env CARGO_INCREMENTAL=0 SODIUM_USE_PKG_CONFIG= cargo build --release --locked --offline
  make pkgconfig
}

package() {
  cd $pkgname
  make DESTDIR="$pkgdir" install

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
