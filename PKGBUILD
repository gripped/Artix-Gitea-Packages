# Maintainer: Evangelos Foutras <foutrelis@archlinux.org>

pkgname=libmemcached-awesome
_name=${pkgname/-awesome}
pkgver=1.2.0
pkgrel=1
pkgdesc="C/C++ client library and tools for the memcached server"
arch=('x86_64')
url="https://awesomized.github.io/libmemcached/"
license=(BSD-3-Clause)
depends=(
  glibc
  libevent
  libgcc
  libsasl
  libstdc++
  openssl
)
makedepends=('cmake' 'memcached' 'python-sphinx' 'python-sphinx_rtd_theme')
provides=('libmemcached')
conflicts=('libmemcached')
replaces=('libmemcached')
options=('!debug') # some interaction with FIXTURES_OPTIONS_CONFIG makes it
                   # look in the wrong directory (/usr/src/..) for the file
source=(
  https://github.com/awesomized/libmemcached/archive/$pkgver/$pkgname-$pkgver.tar.gz
)
sha256sums=('c42a29e9898ae2827b83d81e9a58ae9fa2889d9e72da79886920ba2d7e67df08')

build() {
  local cmake_options=(
    -B build
    -D BUILD_DOCS=OFF
    -D BUILD_DOCS_MANGZ=OFF
    -D BUILD_TESTING=ON
    -D CMAKE_BUILD_TYPE=None
    -D CMAKE_INSTALL_PREFIX=/usr
    -D ENABLE_HASH_FNV64=ON
    -D ENABLE_HASH_HSIEH=ON
    -D ENABLE_HASH_MURMUR=ON
    -D ENABLE_MEMASLAP=ON
    -D ENABLE_OPENSSL_CRYPTO=ON
    -D ENABLE_SASL=ON
    -S libmemcached-$pkgver
  )

  CFLAGS+=' -ffat-lto-objects'
  CXXFLAGS+=' -ffat-lto-objects'

  cmake "${cmake_options[@]}"
  cmake --build build --verbose
}

check() {
  local ctest_flags=(
    --test-dir build
    --output-on-failure
    --parallel "$(nproc)"
  )

#  ctest "${ctest_flags[@]}"
}

package() {
  DESTDIR="$pkgdir" cmake --install build
  install -Dm644 libmemcached-$pkgver/LICENSE -t "$pkgdir/usr/share/licenses/$pkgname"
}

# vim:set ts=2 sw=2 et:
