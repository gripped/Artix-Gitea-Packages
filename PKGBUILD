# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=quill
pkgver=14.1.0
pkgrel=1
pkgdesc='Ultra-low-latency asynchronous C++17 logging and metrics library for performance-critical applications'
arch=(any)
url='https://quillcpp.readthedocs.io/'
license=(MIT)
depends=()
makedepends=(cmake
             git)
source=(git+https://github.com/odygrd/quill#tag=v$pkgver)
sha256sums=('5c84d9c463ac96ddd8e45af79972ea3552fbf175681b843aa21f90d04ec1c372')

build() {
  cmake -B build -S $pkgname \
    -DCMAKE_INSTALL_PREFIX=/usr
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 $pkgname/LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
