# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=marknote
pkgver=1.7.0
pkgrel=2
pkgdesc='A simple markdown note management app'
url='https://apps.kde.org/marknote/'
arch=(x86_64)
license=(GPL-2.0-or-later)
depends=(
  breeze-icons
  glibc
  kcolorscheme
  kconfig
  kcoreaddons
  kguiaddons
  ki18n
  kirigami
  kirigami-addons
  kmime
  knotifications # QML
  kwindowsystem
  libstdc++
  md4c
  md4qt
  qt6-base
  qt6-declarative
  qt6-svg
  syntax-highlighting # QML
)
makedepends=(
  extra-cmake-modules
)
source=(
  https://download.kde.org/stable/$pkgname/$pkgname-$pkgver.tar.xz{,.sig}
)
sha256sums=('0d2f1798bc07005cc80e43a6f1b707d29582bed951e26fc59eaa3e54516dfa7b'
            'SKIP')
validpgpkeys=(39FFA93CAE9C6AFC212AD00202325448204E452A) # Carl Schwan <carl@carlschwan.eu>

build() {
  cmake -B build -S $pkgname-$pkgver
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
