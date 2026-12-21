# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Jan Alexander Steffens (heftig) <heftig@archlinux.org>

pkgname=libphonenumber
pkgver=9.0.46
pkgrel=2
epoch=1
pkgdesc="Google's common library for parsing, formatting, and validating international phone numbers"
url="https://github.com/googlei18n/libphonenumber"
arch=(x86_64)
license=('Apache-2.0 AND BSD-3-Clause')
depends=(
  abseil-cpp
  glibc
  icu
  libgcc
  libstdc++
  protobuf
)
makedepends=(
  cmake
  git
  gtest
  jre-openjdk-headless
)
source=(
  "git+$url#tag=v$pkgver"
  0001-Use-find_package-for-protobuf.patch
  0002-Fix-BUILD_STATIC_LIB-OFF.patch
)
b2sums=('9cfc653ad54c88cd85304adbee05458bee6b9403810101f785d3dc469f6c79188de12fb26363d841d740d0446b066c5b94419e8d8afe91e5c9d1168464168165'
        '5cee7329e96900534a0267b5e2abb4edc6a4211ca7d103fecffaf83ddd191f5a0df6f111ec429354d3ec74648d40638ad7f205de4e505ccdefa1fb6eeeb0a23d'
        '55d7a0fa4ce5bcfc79f4989f8bd5290033c691a72910da29c188f5ea72c8f2f6a9e3353a426228ef274a0ef836dd827434cb0e32a45c9c81e64e17b93451b1c5')

prepare() {
  cd $pkgname

  # Use official protobuf cmake target instead of
  # custom one, fixes build with protobuf 23
  git apply -3 ../0001-Use-find_package-for-protobuf.patch

  # Fix building test with BUILD_STATIC_LIB=OFF
  git apply -3 ../0002-Fix-BUILD_STATIC_LIB-OFF.patch
}

build() {
  local cmake_options=(
    -D BUILD_STATIC_LIB=OFF
    -D CMAKE_BUILD_TYPE=None
    -D CMAKE_CXX_STANDARD=17
    -D CMAKE_INSTALL_PREFIX=/usr
    -D USE_BOOST=OFF
    -D USE_STDMUTEX=ON
  )

  cmake -S $pkgname/cpp -B build "${cmake_options[@]}"
  cmake --build build
}

check() {
  cmake --build build --target tests
}

package() {
  depends+=(
    libicu{uc,i18n}.so
    libprotobuf.so
  )
  provides+=(
    libgeocoding.so
    libphonenumber.so
  )

  DESTDIR="$pkgdir" cmake --install build

  install -Dt "$pkgdir/usr/share/licenses/$pkgname" -m644 $pkgname/LICENSE.Chromium
}

# vim:set sw=2 sts=-1 et:
