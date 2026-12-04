# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=freecell-solver
pkgver=6.16.0
pkgrel=2
pkgdesc='A program that automatically solves layouts of Freecell and similar variants of Card Solitaire'
arch=(x86_64)
url='https://fc-solve.shlomifish.org'
license=(MIT)
depends=(
  bash
  glibc
)
makedepends=(
  asciidoctor
  cmake
  git
  gperf
  perl-moo
  perl-path-tiny
  perl-template-toolkit
  python-pysol_cards
  rinutils
)
optdepends=(
  'python-pysol_cards: for the Python interface'
)
source=(
  git+https://github.com/shlomif/fc-solve#tag=freecell-solver-$pkgver
  git+https://github.com/shlomif/xxHash-wrapper
)
sha256sums=('b5c6a0b41e7c9af6c362ff64d597bbd3d425240b34ffeed3853bbdeaea6fb37b'
            'SKIP')

prepare() {
  cd fc-solve
  git cherry-pick -n 8748dcb4a66738d9a6f4b5c16f1fe198163f9211 # Drop six dependency

  git submodule init
  git submodule set-url fc-solve/source/xxHash-wrapper "$srcdir"/xxHash-wrapper
  git -c protocol.file.allow=always submodule update fc-solve/source/xxHash-wrapper
}

build() {
  cmake -B build -S fc-solve/fc-solve/source \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DFCS_WITH_TEST_SUITE=OFF \
    -DBUILD_STATIC_LIBRARY=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 fc-solve/fc-solve/source/COPYING.txt -t "$pkgdir"/usr/share/licenses/$pkgname
}
