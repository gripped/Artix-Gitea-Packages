# Maintainer: Balló György <ballogyor+arch at gmail dot com>
# Maintainer: Bruno Pagani <archange@archlinux.org
# Contributor: Doug Newgard <scimmia at archlinux dot org>
# Contributor: XavierCLL <xavier.corredor.llano (a) gmail.com>
# Contributor: SaultDon <sault.don gmail>
# Contributor: Lantald < lantald at gmx.com >
# Contributor: Thomas Dziedzic < gostrc at gmail >
# Contributor: dibblethewrecker dibblethewrecker.at.jiwe.dot.org
# Contributor: Gerardo Exequiel Pozzi <vmlinuz386@yahoo.com.ar>
# Contributor: Eric Forgeot < http://esclinux.tk >

pkgname=qgis
pkgver=4.4.1
pkgrel=1
pkgdesc='Geographic Information System (GIS) that supports vector, raster & database formats'
arch=(x86_64)
url='https://qgis.org/'
license=(GPL-2.0-or-later)
depends=(
  abseil-cpp
  draco
  exiv2
  expat
  libgcc
  libstdc++
  gdal
  geos
  glibc
  gsl
  hdf5
  hicolor-icon-theme
  libspatialite
  libxml2
  libzip
  netcdf
  ocl-icd
  pdal
  postgresql-libs
  proj
  protobuf
  python
  python-gdal
  python-jinja
  python-numpy
  python-owslib
  python-packaging
  python-psycopg2
  python-pyqt6
  python-qscintilla-qt6
  python-yaml
  qca-qt6
  qscintilla-qt6
  qt6-3d
  qt6-5compat
  qt6-base
  qt6-declarative
  qt6-imageformats
  qt6-multimedia
  qt6-positioning
  qt6-serialport
  qt6-svg
  qt6-tools
  qt6-webengine
  qtkeychain-qt6
  qwt
  sqlite
  zlib
  zstd
)
makedepends=(
  cmake
  fcgi
  ninja
  opencl-clhpp
  pyqt-builder
  sip
  wayland-protocols
)
optdepends=(
  'fcgi: Map server'
  'gpsbabel: GPS Tools plugin'
)
source=("https://qgis.org/downloads/$pkgname-$pkgver.tar.bz2"
         3aba6ac55b9aa84bfe38f792e452b19a868e034f.patch
         68e0ad8fb5fa724e6699915c006c961812d946bf.patch
         331064f2df3e7726765b04241ba8cb52bba3dc80.patch
         pyqt-6.12.patch)
sha256sums=('78b2b8194bfbd7f267a77d4ab6f3887ffbc767d433a5a854ac67ce706085dd03'
            '76bb2618ad3e78f16668a98e85f256c19925f3eb6033ee3e9de1c7c1b8809487'
            'befa689c3f18cd156b67e148ff573ba499983a15cf407a601f429f53045d3f0e'
            '478e5042691acd03dfebfdb3aba1f41f18b6e1177f3de6864acf32515c4fca49'
            '24ff5aebde9d277612d9a79fb727dfe91eb2fac2fb054c80553ccd23b8f35696')

prepare() {
  cd $pkgname-$pkgver
  patch -p1 -i ../pyqt-6.12.patch
  patch -Np1 -i ../3aba6ac55b9aa84bfe38f792e452b19a868e034f.patch
  patch -Np1 -i ../68e0ad8fb5fa724e6699915c006c961812d946bf.patch
  patch -Np1 -i ../331064f2df3e7726765b04241ba8cb52bba3dc80.patch
}

build() {
  cmake -S $pkgname-$pkgver -B build -G Ninja \
    -DCMAKE_INSTALL_PREFIX='/usr' \
    -DWITH_3D=TRUE \
    -DWITH_QUICK=TRUE \
    -DQGIS_QML_SUBDIR=lib/qt/qml \
    -DWITH_SERVER=TRUE \
    -DWITH_CUSTOM_WIDGETS=TRUE \
    -DBINDINGS_GLOBAL_INSTALL=TRUE \
    -DQGIS_MANUAL_SUBDIR=share/man \
    -DWITH_PDAL=TRUE \
    -DWITH_INTERNAL_SPATIALINDEX=TRUE # https://github.com/libspatialindex/libspatialindex/issues/276
    # https://github.com/qgis/QGIS/issues/48374
    #-DWITH_INTERNAL_LAZPERF=FALSE \
    # https://github.com/qgis/QGIS/issues/35440
    #-DWITH_PY_COMPILE=TRUE \

  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 $pkgname-$pkgver/rpm/sources/qgis-mime.xml "$pkgdir/usr/share/mime/packages/qgis.xml"
}
