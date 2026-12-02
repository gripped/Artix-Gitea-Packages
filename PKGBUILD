# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=md4qt
pkgver=5.5.0
pkgrel=1
pkgdesc='C++ library for parsing Markdown'
url='https://invent.kde.org/libraries/md4qt'
arch=(x86_64)
license=(MIT)
depends=(
  glibc
  libstdc++
  qt6-base
)
makedepends=(
  extra-cmake-modules
)
source=(
  https://download.kde.org/stable/$pkgname/$pkgver/$pkgname-$pkgver.tar.xz{,.sig}
)
sha256sums=('6a2ec70b0691ea7af782692387d32d7772dd6f781e1d3bcd80027622beca182f'
            'SKIP')
validpgpkeys=(C4121E61D794248B46B0B7DEB4C634B3B5921762) # Igor Mironchik <igor.mironchik@gmail.com>

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DCMAKE_BUILD_TYPE=None \
    -DBUILD_MD4QT_TESTS=OFF \
    -DBUILD_SHARED_LIBS=ON
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 $pkgname-$pkgver/LICENSES/MIT.txt -t "$pkgdir"/usr/share/licenses/$pkgname
}
