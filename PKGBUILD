# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
pkgname=tlottie
pkgver=1.0.7
pkgrel=1
pkgdesc="Rust library for drawing Lottie animations"
arch=('x86_64')
url="https://github.com/dkaraush/tlottie"
license=('MIT')
depends=('glibc' 'libgcc')
makedepends=('rust')
source=("$pkgname-$pkgver.tar.gz::https://github.com/dkaraush/tlottie/archive/refs/tags/v${pkgver}.tar.gz"
        "$pkgname-avx-kernels.patch::https://github.com/dkaraush/tlottie/commit/a6cfeca0eced229de6d84cb545e207f846d326bd.patch"
        "$pkgname-cargo-lock-1.0.7.patch::https://github.com/dkaraush/tlottie/commit/59164037c284f877c75b9b791d2cdd098b4352a9.patch")
sha512sums=('2cb7435b25cd081278bc59a46f3529d59f251e9e4f624c1561154d092bc5891b8542da78d278ebf6fac97e6ea9d1d343ae1e36415adac2e13e1c65d0d05a4cd0'
            '39f911f6162c4930af48c55f7d5c015a2caec9cb73309cb634f413bb1946f904d5d7c5222f054238dbd192d61f49161a9bb6d1b81805acc1ea0823954744c3ec'
            '6fcf2cabf0a17f24343626da4266b21e46ffb8fc4e65485fa2d8e85f14c5a6e43b43b4dee5997bc8af45f62c9db617c0158aa07207a056040e11eaae545fdc58')

prepare() {
  cd "$pkgname-$pkgver"

  patch -Np1 -i ../$pkgname-avx-kernels.patch
  patch -Np1 -i ../$pkgname-cargo-lock-1.0.7.patch

  cargo fetch --locked --target host-tuple
}

build() {
  cd "$pkgname-$pkgver"

  cargo build --release --frozen --features c-api
}

# check() {
#   cd "$pkgname-$pkgver"
#
#   cargo test --frozen --features c-api
# }

package() {
  cd "$pkgname-$pkgver"

  install -Dm755 -t "$pkgdir/usr/lib" target/release/libtlottie.so
  install -Dm644 -t "$pkgdir/usr/include" include/tlottie.h
  install -Dm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
