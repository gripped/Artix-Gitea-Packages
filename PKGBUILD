# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Pekka Ristola <pekkarr [at] protonmail [dot] com>

pkgname=rapidfuzz-cpp
pkgver=4.2.0
pkgrel=1
pkgdesc='Rapid fuzzy string matching in C++ using the Levenshtein Distance'
arch=(any)
url='https://github.com/rapidfuzz/rapidfuzz-cpp'
license=(MIT)
depends=(cmake)
makedepends=(git catch2 ninja)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('434635ad78365a7e88ffb20eaaa6c4ede5dc56133427e5f957d06b57ca22cfa9489664e30e2de0d4c96ee26e9a113ea1a16d427465d8c01a13422a6edd9842cb')
b2sums=('165ac82c39922b9d9da302b2f6d7551415c59e771c04e7bbb99749b2679b0c1c02a9ced25f86dbfedbf4c5a737de164dc09358a34afaee61b43127d624e24ef7')

build() {
  local cmake_options=(
    -B build
    -S "$pkgname"
    -G Ninja
    -W no-author
    -D CMAKE_BUILD_TYPE=None
    -D CMAKE_INSTALL_PREFIX=/usr
    -D RAPIDFUZZ_BUILD_TESTING=ON
    -D RAPIDFUZZ_ENABLE_LINTERS=ON
  )

  cmake "${cmake_options[@]}"

  cmake --build build
}

check() {
  ctest --test-dir build --output-on-failure
}

package() {
  DESTDIR="$pkgdir" cmake --install build

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" "$pkgname/LICENSE"
}
