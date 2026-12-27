# Maintainer: Antonio Rojas <arojas@archlinux,org>

pkgname=dragon-media-backend
pkgver=0.91.0
pkgrel=3
pkgdesc='Qt C++ library intended for desktop music players'
arch=(x86_64)
url='https://invent.kde.org/libraries/dragon-media-backend'
license=(LGPL-2.1-only LGPL-3.0-only)
depends=(
  ffmpeg
  glibc
  kcoreaddons
  ki18n
  kio
  libcdio
  libgcc
  libpipewire
  libpulse
  libstdc++
  qt6-base
  qt6-declarative
  sdl3
)
makedepends=(
  extra-cmake-modules
  kissfft
  qcoro
)
source=(
  https://download.kde.org/unstable/dragon-media-backend/$pkgname-$pkgver.tar.xz{,.sig}
)
sha256sums=('383b7c04d222b8c15eacc19efb1a968298ed6e5a1f62fd4ceb74050f1ea2afae'
            'SKIP')
validpgpkeys=(C0408180825AB4C023B865A2E50DF1C6976AF656) # Ian Monroe <imonroe@kde.org>

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
