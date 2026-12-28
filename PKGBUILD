# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Grey Christoforo

pkgname=python-pivy
pkgver=0.6.12
pkgrel=1
epoch=1
pkgdesc='Python bindings to Coin3D'
arch=(x86_64)
url='https://github.com/coin3d/pivy'
license=(ISC)
depends=(
  glibc
  libgcc
  libstdc++
  coin
  python
  pyside6
  python-numpy
  qt6-base
  soqt
)
makedepends=(
  git
  cmake
  glu
  swig
)
source=("$pkgname::git+$url#tag=$pkgver")
sha512sums=('e2227c37f99072f301d0b8c03e03dc7ac2ad33adec79601bf17b225d4ffac2a94a67924a3b8f23c85e87c87ba47116ed24f66bac7aaf28fff3d7de16c001b647')
b2sums=('4ec329022da82ae89fb36e10fbdeb7ecd0c810ca9fa7e7b661addaa9d367fa02c880b0eb3c72674bb2843a21b1d167cb2b4a7c1f555dc9080084933d6febe44b')

build() {
  cd "$pkgname"

  # NOTE: out-of-tree build broken: https://github.com/coin3d/pivy/issues/72
  local cmake_options=(
    -B build
    -D CMAKE_BUILD_TYPE=None
    -D CMAKE_INSTALL_PREFIX=/usr
    -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    -D PIVY_USE_QT6=ON
    -W no-dev
  )
  cmake "${cmake_options[@]}"
  cmake --build build
}

package() {
  cd "$pkgname"

  DESTDIR="$pkgdir" cmake --install build

  # compile Python bytecode as cmake does not do that for us
  python -m compileall -d /usr/lib "$pkgdir/usr/lib"
  python -O -m compileall -d /usr/lib "$pkgdir/usr/lib"

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
