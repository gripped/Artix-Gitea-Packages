# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Adrian Perez de Castro <aperez@igalia.com>

pkgname=mold
pkgver=3.1.0
pkgrel=1
pkgdesc='A Modern Linker'
arch=(x86_64)
url='https://github.com/rui314/mold'
license=(MIT)
depends=(
  glibc
  libgcc
  zlib
  zstd
)
makedepends=(
  git
  rust
)
checkdepends_aarch64=(clang)
options=(!lto)
source=(
  "${pkgname}::git+${url}.git#tag=v${pkgver}"
  no-libexec.patch
)
sha512sums=('283bc02e348b9524cdc6338147cea27f9ffce1c55305c16d4e146dfd3f0eb32ebe3378fa92a1053b2e15e17cb45fc64de308ca957592533866e2512f8bac10fb'
            'f3436038929dfdf5ac38b3119e3f57b0ff0f0ded66da6237de066ceaa530450dedbf2dc14fef621481d8bac9a40ca449764d721b722955ea183f640f20a6c85b')
b2sums=('4859735a5ffc515edd9b37e3636496181e86c1a5f2f366341712c2a6590d910c847b2d7c18b4074e018af6009025267167c4b70a2b5c50e5e58c40d64ed3eeb0'
        '92029eda741ea3fc3f7c671db421e53f923c0c29443829dbd5ceb4642b24981340cbc35c1d301f5490b705617d651c4806333438a657371765fd6e8ea243945e')

prepare() {
  cd "$pkgname"

  # prefer /usr/lib over /usr/libexec
  patch -p1 -i "$srcdir/no-libexec.patch"

  # download dependencies
  cargo fetch --locked --target host-tuple
}

build() {
  cd "$pkgname"

  # prefer system zstd
  export ZSTD_SYS_USE_PKG_CONFIG=1

  cargo build --frozen --release --package mold
}

check() {
  cd "$pkgname"

  cargo test --frozen
}

package() {
  cd "$pkgname"

  DESTDIR="$pkgdir" PREFIX=/usr ./install-mold.sh

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
