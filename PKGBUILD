# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Yiyao Yu <yuydevel at protonmail dot com>
# Contributor: Moritz Lipp <mlq@pwmt.org>

pkgname=bear
pkgver=4.3.0
pkgrel=1
pkgdesc='A tool to generate compilation database for clang tooling'
arch=(x86_64)
url='https://github.com/rizsotto/Bear'
license=(GPL-3.0-or-later)
depends=(
  sh
  glibc
  libgcc
)
makedepends=(
  git
  rust
)
options=(!lto)
source=(
  "$pkgname::git+$url.git#tag=$pkgver"
)
sha512sums=('958c0bb5e20aa36b7f679d8f67e6c458a4e613a90c5019865afcfda9a3626b19e79d8b8d81c7f5d740691e0dd5162ac4323508c41822c4336d76a067e22fa4eb')
b2sums=('176d669547ff0b771fa783c56560ca2292d8879fa80a3c62f1947a985bace50fed8cb4bdd12c27e17172d895dd8fed899874a588dbdbf9b90b3aff8cf8ec91f4')

prepare() {
  cd "$pkgname"

  # download dependencies
  cargo fetch --locked --target host-tuple
}

build() {
  cd "$pkgname"

  cargo build --frozen --release

  # generate shell completions
  ./target/release/generate-completions target/release/completions
}

check() {
  cd "$pkgname"

  cargo build
  cargo test
}

package() {
  cd "$pkgname"

  DESTDIR="$pkgdir" PREFIX=/usr LIBEXECDIR=/usr/lib ./scripts/install.sh
}
