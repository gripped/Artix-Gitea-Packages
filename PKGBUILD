# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=grantlee-editor
pkgver=26.12.0
pkgrel=1
pkgdesc='Editor for Grantlee themes'
arch=(x86_64)
url='https://kontact.kde.org/'
license=(GPL-2.0-or-later)
depends=(akonadi-contacts
         glibc
         grantleetheme
         karchive
         kcompletion
         kconfig
         kconfigwidgets
         kcontacts
         kcoreaddons
         kcrash
         kdbusaddons
         ki18n
         kio
         kmime
         ktextaddons
         kwidgetsaddons
         kxmlgui
         libgcc
         libstdc++
         messagelib
         pimcommon
         qt6-base
         qt6-webengine
         syntax-highlighting)
makedepends=(extra-cmake-modules
             kdoctools)
groups=(kde-applications
        kde-pim)
source=(https://download.kde.org/stable/release-service/$pkgver/src/$pkgname-$pkgver.tar.xz{,.sig})
sha256sums=('6848f54035e213151b485e45630721a95a31b77761372a0baddc08af7e8a4b1e'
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
