# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Yiyao Yu <yuydevel at protonmail dot com>
# Contributor: Moritz Lipp <mlq@pwmt.org>

pkgname=bear
pkgver=4.3.1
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
sha512sums=('7667438cb03b0cbc86e1420065e0f83976239d881d631ff8171667ca75e8d827ec0a036bb2409b78a9d300ea559e9a500a80bbdc48697f2e825215ea046c2a0c')
b2sums=('824f48f02dc691752e74b2262159481153a0e156d88838299237429c08c108000edb8a700e9adf3054e4cc0b51a9e0c2181d9cf445604138cf9969f1666aa157')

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
