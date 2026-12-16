# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=alligator
pkgver=26.12.0
pkgrel=1
pkgdesc='Kirigami-based RSS reader'
url='https://apps.kde.org/alligator/'
arch=(x86_64)
license=(GPL-2.0-or-later
         LGPL-2.0-or-later)
depends=(glibc
         kconfig
         kcoreaddons
         ki18n
         kirigami
         kirigami-addons
         libgcc
         libstdc++
         qqc2-desktop-style
         qt6-base
         qt6-declarative
         syndication)
makedepends=(extra-cmake-modules
             python)
groups=(kde-applications
        kde-network)
source=(https://download.kde.org/stable/release-service/$pkgver/src/$pkgname-$pkgver.tar.xz{,.sig})
sha256sums=('627bff2abcd31c36ae90cdf65f45ebcf0bac648d37d878025a2c1a086446dbc0'
            'SKIP')
validpgpkeys=(CA262C6C83DE4D2FB28A332A3A6A4DB839EAA6D7  # Albert Astals Cid <aacid@kde.org>
              F23275E4BF10AFC1DF6914A6DBD2CE893E2D1C87  # Christoph Feck <cfeck@kde.org>
              D81C0CB38EB725EF6691C385BB463350D6EF31EF) # Heiko Becker <heiko.becker@kde.org>

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
