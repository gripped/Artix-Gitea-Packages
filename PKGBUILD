# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=mimetreeparser
pkgver=26.12.0
pkgrel=1
pkgdesc='Parser for MIME trees'
arch=(x86_64)
url='https://kontact.kde.org'
license=(LGPL-2.0-or-later)
depends=(glibc
         gpgmepp
         kcalendarcore
         kcolorscheme
         kcoreaddons
         ki18n
         kio
         kirigami
         kmbox
         kmime
         kservice
         kwidgetsaddons
         libkleo
         libstdc++
         qgpgme
         qt6-base
         qt6-declarative
         qt6-webengine)
makedepends=(extra-cmake-modules)
optdepends=('kirigami-addons: Itinerary integration')
source=(https://download.kde.org/stable/release-service/$pkgver/src/$pkgname-$pkgver.tar.xz{,.sig})
sha256sums=('7b56c1fd94d6261ada7af3911ebe0b82ef416f0ee6376d78441c4315ed500c54'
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
