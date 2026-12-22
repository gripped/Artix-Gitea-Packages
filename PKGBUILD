# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Bruno Pagani <archange@archlinux.org>
# Contributor: Jakub Klinkovský <lahwaacz at archlinux dot org>

pkgname=mgard
pkgver=1.7.0
pkgrel=2
pkgdesc="MultiGrid Adaptive Reduction of Data"
arch=(x86_64)
url="https://github.com/CODARcode/MGARD"
license=(Apache-2.0)
depends=(
  abseil-cpp
  glibc
  libgcc
  libgomp
  libstdc++
  protobuf libprotobuf.so
  zlib libz.so
  zstd libzstd.so
)
makedepends=(
  catch2
  cmake
  ninja
  python
  #tclap # 1.4 required but not packaged
)
source=(${url}/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz
        fix-test-tolerance.patch)
b2sums=('226074ceb48682da9bc9d1fbdca1cc7a5094d07bd7562a9286d46399201cd3824a41e5908bfa363dbe7b57c563ea03f412b8857293637170ace00be300dbab1b'
        '38eb6c7f232e3374e3c3ded30632230b5c7afdf9e0b075d7cfc8977c9379d0b9d9f1325e5b4be9e4c36a467df2da5e99ba2207ab3c27ea0048d89d698d490e61')

prepare() {
  cd ${pkgname^^}-${pkgver}
  # Increase tolerance for floating-point comparison in a test
  patch -p1 < ../fix-test-tolerance.patch
}

build() {
  local cmake_options=(
    -B build
    -S ${pkgname^^}-${pkgver}
    -G Ninja
    -W no-dev
    -DCMAKE_BUILD_TYPE=None
    -DCMAKE_INSTALL_PREFIX=/usr
    -DMGARD_ENABLE_SERIAL=ON
    -DMGARD_ENABLE_OPENMP=ON
    -DMGARD_ENABLE_MDR=ON
    #-DMGARD_ENABLE_CLI=ON  requires tclap 1.4
    -DBUILD_TESTING=ON
  )
  cmake "${cmake_options[@]}"
  cmake --build build
}

check() {
  # Upstream is missing the integration with ctest
  OMP_NUM_THREADS=4 ./build/bin/tests
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
