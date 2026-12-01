# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Pekka Ristola <pekkarr [at] protonmail [dot] com>

pkgname=rapidfuzz-cpp
pkgver=3.3.5
pkgrel=1
pkgdesc='Rapid fuzzy string matching in C++ using the Levenshtein Distance'
arch=(any)
url='https://github.com/rapidfuzz/rapidfuzz-cpp'
license=(MIT)
depends=(cmake)
makedepends=(git catch2 ninja)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('53c1752b7f8aae9d59f9cae3f4444b84a1c115b54c684eadde30590c992dcf2e8ada664970e2ba856d947edd66a7cbc9ff693fd01c576d8802612998d9531d65')
b2sums=('8a23a6a41bc6a08cdb3f03a01538076f0ec972b0f103ad3ee1b14bf90320153d6f4956359f56fb8387ce0485ba456742fa76ee87f2ebe0a8249cb1b6e4e39279')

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
