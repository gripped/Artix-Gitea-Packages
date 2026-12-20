# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>

pkgname=krdc
pkgver=26.12.0
pkgrel=2
pkgdesc='Remote Desktop Client'
url='https://apps.kde.org/krdc/'
arch=(x86_64)
license=(GPL-2.0-or-later LGPL-2.0-or-later)
depends=(
  glibc
  kbookmarks
  kcmutils
  kcompletion
  kconfig
  kconfigwidgets
  kcoreaddons
  kcrash
  kdnssd
  kguiaddons
  ki18n
  knotifyconfig
  kstatusnotifieritem
  kwidgetsaddons
  kxmlgui
  libssh
  libstdc++
  qt6-base
  qtkeychain-qt6
  wayland
)
makedepends=(
  extra-cmake-modules
  freerdp
  kdoctools
  libkscreen
  libvncserver
  spice-gtk
)
optdepends=(
  'freerdp: RDP support'
  'keditbookmarks: to edit bookmarks'
  'libkscreen: RDP support'
  'libvncserver: VNC support'
  'spice-gtk: SPICE support'
)
groups=(
  kde-applications
  kde-network
)
source=(
  https://download.kde.org/stable/release-service/$pkgver/src/$pkgname-$pkgver.tar.xz{,.sig}
  https://invent.kde.org/network/krdc/-/commit/003158851612ceb586af98b0abcff02d2e9317cd.patch
)
sha256sums=('08c58b5fb8772ac53d0c726726bd00939ff1af13b8819eb9f4c6e7e6175e6a51'
            'SKIP'
            '7729135a5e8f8c5c021a577f0c85c2e8283e87ad5304a16d84bb265680e6af64')
validpgpkeys=(CA262C6C83DE4D2FB28A332A3A6A4DB839EAA6D7  # Albert Astals Cid <aacid@kde.org>
              F23275E4BF10AFC1DF6914A6DBD2CE893E2D1C87  # Christoph Feck <cfeck@kde.org>
              D81C0CB38EB725EF6691C385BB463350D6EF31EF) # Heiko Becker <heiko.becker@kde.org>

prepare() {
  patch -d $pkgname-$pkgver -p1 < 003158851612ceb586af98b0abcff02d2e9317cd.patch # https://bugs.kde.org/show_bug.cgi?id=530544
}

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
