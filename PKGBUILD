# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=quill
pkgver=14.0.0
pkgrel=1
pkgdesc='Ultra-low-latency asynchronous C++17 logging and metrics library for performance-critical applications'
arch=(any)
url='https://quillcpp.readthedocs.io/'
license=(MIT)
depends=()
makedepends=(cmake
             git)
source=(git+https://github.com/odygrd/quill#tag=v$pkgver)
sha256sums=('a6f8c881375511a6f955d4689279d1ae12f7dbd11634000bb86b1e6eba54b3a0')

build() {
  cmake -B build -S $pkgname \
    -DCMAKE_INSTALL_PREFIX=/usr
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 $pkgname/LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
