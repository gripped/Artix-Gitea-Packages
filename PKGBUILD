# Maintainer: Antonio Rojas <arojas@archlinux.org>

pkgname=libcerf
epoch=1
pkgver=3.10
pkgrel=1
pkgdesc='Self-contained numeric library that provides an efficient and accurate implementation of complex error functions'
arch=(x86_64)
url='https://jugit.fz-juelich.de/mlz/libcerf/'
license=(MIT)
depends=(glibc
         libgcc)
makedepends=(cmake
             git)
source=(git+https://jugit.fz-juelich.de/mlz/libcerf#tag=v$pkgver)
sha256sums=('11673db170028b652782e65aa84f504e1ec2a25ba609dbff64b165f66164ec3a')

build() {
  cmake -B build -S $pkgname \
    -DCMAKE_INSTALL_PREFIX=/usr
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build

  install -Dm644 $pkgname/LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
