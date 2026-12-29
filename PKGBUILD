# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-rpds-py
pkgver=2026.12.2
pkgrel=1
pkgdesc='Python bindings to the Rust rpds crate for persistent data structures'
arch=(x86_64)
url='https://github.com/crate-py/rpds'
license=(MIT)
depends=(
  glibc
  libgcc
  python
)
makedepends=(
  git
  python-build
  python-maturin
  python-installer
)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('f9d46e9f66d1caaee36c1796f77178a0296acab35521bbc24678ce0d2fb8f1f4e9b77ce7deed16ebea86a71bbe84da1d845b388abd1ceced282f58999fc6df85')
b2sums=('9789c811f59a53804ebad25903dea2ba9d76216d620b09ade96edfde224ee165553d09d49fbc64c40dd090887cb5691ebb2ac51cda4f9295a5eda6cb23f575f1')

prepare() {
  cd "$pkgname"

  # download dependencies
  cargo fetch --locked --target host-tuple
}

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
