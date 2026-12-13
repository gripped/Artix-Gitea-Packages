# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Pekka Ristola <pekkarr [at] protonmail [dot] com>

pkgname=rapidfuzz-cpp
pkgver=3.4.0
pkgrel=1
pkgdesc='Rapid fuzzy string matching in C++ using the Levenshtein Distance'
arch=(any)
url='https://github.com/rapidfuzz/rapidfuzz-cpp'
license=(MIT)
depends=(cmake)
makedepends=(git catch2 ninja)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('a78ed7b2863838e3754ad8386368fe6493e9febbdf60d5acb78705c1fe74c955f88650485c3d3f7510a07a44b3dda5f8ee0bd9fab36f479b7a987e47ca760ca6')
b2sums=('3aa88df76dff02833480af6d97185f762464096d3df3b7a90f2ae98748a6fc075bfbd83769fd225ae8ebb422d3e76854560a6cac30e79c6b9e164b8623b8e07c')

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
