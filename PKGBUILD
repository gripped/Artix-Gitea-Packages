# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=md4qt
pkgver=5.4.4
pkgrel=3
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
  shared-library.patch
)
sha256sums=('a105abe8bdb24dcf7418670a62ae0a9f45107fa1ec315f01b32a7cd32b9de787'
            'SKIP'
            '53704369c247c1e20cb08bf91d849b0e88dbc99ba542acde10f25c35a26efdb3')
validpgpkeys=(C4121E61D794248B46B0B7DEB4C634B3B5921762) # Igor Mironchik <igor.mironchik@gmail.com>

prepare() {
  patch -d $pkgname-$pkgver -p1 < shared-library.patch # Build shared lib
}

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DCMAKE_BUILD_TYPE=None \
    -DBUILD_MD4QT_TESTS=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 $pkgname-$pkgver/LICENSES/MIT.txt -t "$pkgdir"/usr/share/licenses/$pkgname
}
