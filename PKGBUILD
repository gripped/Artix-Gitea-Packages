# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Ronald van Haren <ronald@archlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>
# Contributor: Tobias Powalowski <tpowa@archlinux.org>

pkgname=digikam
pkgver=9.2.0
pkgrel=1
pkgdesc='An advanced digital photo management application'
arch=(x86_64)
license=(GPL-2.0-or-later)
url='https://www.digikam.org/'
depends=(
  akonadi-contacts
  exiv2
  expat
  ffmpeg
  glib2
  glibc
  imagemagick
  jasper
  kcalendarcore
  kcompletion
  kconfig
  kconfigwidgets
  kcontacts
  kcoreaddons
  kfilemetadata
  ki18n
  kiconthemes
  kio
  knotifications
  knotifyconfig
  kservice
  kwallet
  kwidgetsaddons
  kxmlgui
  lcms2
  lensfun
  libgcc
  libglvnd
  libgomp
  libgphoto2
  libheif
  libjpeg-turbo
  libjxl
  libksane
  libpng
  libstdc++
  libtiff
  libx11
  libxml2
  libxslt
  llama-cpp
  opencv
  perl
  perl-image-exiftool
  qt6-base
  qt6-multimedia
  qt6-networkauth
  qt6-scxml
  qt6-svg
  qt6-webengine
  sh
  solid
  sonnet
  threadweaver
  x265
  zlib
)
makedepends=(
  boost
  doxygen
  eigen
  extra-cmake-modules
  kdoctools
)
optdepends=(
  'darktable: RAW import'
  'hugin: panorama tool'
  'qt6-imageformats: support for additional image formats (WEBP, TIFF)'
  'rawtherapee: RAW import'
)
source=(
  https://download.kde.org/stable/$pkgname/${pkgver%-*}/digiKam-$pkgver.tar.xz{,.sig}
  opencv-5.patch
  disable-aesthetic-detector.patch
)
sha256sums=('51a1200367364dce79d3e1abe48a9873d1b0a78d2444be21b6de098ec594718f'
            'SKIP'
            'e06c5ccb8801dd9f35492e4716c509c8c99aef43c2e55091788d462580bcbced'
            '2424fc4a3ce5f6c6a821f24696487aa8ece97f27c5fe9f8a0b1fc6f61c07281f')
validpgpkeys=(D1CF2444A7858C5F2FB095B74A77747BC2386E50) # digiKam.org (digiKam project) <digikamdeveloper@gmail.com>

prepare() {
  patch -d $pkgname-$pkgver -p1 < opencv-5.patch
  patch -d $pkgname-$pkgver -p1 < disable-aesthetic-detector.patch # Tensorflow models are not supported on openCV 5.1
}

build() {
  cmake -B build -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF \
    -DENABLE_KFILEMETADATASUPPORT=ON \
    -DENABLE_MEDIAPLAYER=ON \
    -DENABLE_AKONADICONTACTSUPPORT=ON \
    -DENABLE_NLSEARCH_LLAMACPP=ON \
    -DENABLE_APPSTYLES=ON
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
