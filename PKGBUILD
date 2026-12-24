# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>

pkgname=kwi
pkgver=0.3.0
pkgrel=1
pkgdesc='Modern and fast terminal for KDE Plasma and other desktops'
arch=(x86_64)
url='https://apps.kde.org/kwi/'
license=(GPL-2.0-only GPL-3.0-only)
depends=(
  glibc
  kcolorscheme
  kconfig
  kconfigwidgets
  kcoreaddons
  kdbusaddons
  kguiaddons
  ki18n
  kiconthemes
  kio
  kirigami
  kirigami-addons
  kirigami-app-components
  knotifications
  kparts
  kpty
  kservice
  kwidgetsaddons
  kwindowsystem
  kxmlgui
  libghostty-vt
  libstdc++
  qqc2-desktop-style
  qt6-base
  qt6-declarative
)
makedepends=(
  extra-cmake-modules
  qt6-shadertools
)
source=(
  https://download.kde.org/stable/$pkgname/$pkgver/$pkgname-$pkgver.tar.xz{,.sig}
)
sha256sums=('76f8d44265704a1a62c8ec6b75763753dbc466344d5597cdf4ce823566f6d141'
            'SKIP')
validpgpkeys=(B3DDDB9F432544A89CF89C573E7B50C5FC57EE47) # Eike Hein <hein@kde.org>

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
