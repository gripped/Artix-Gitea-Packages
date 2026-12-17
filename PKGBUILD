# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Sven-Hendrik Haase <svenstaro@archlinux.org>
pkgname=(manifold python-manifold3d)
pkgver=3.5.5
pkgrel=1
pkgdesc="Geometry library for topological robustness"
arch=('x86_64')
license=('Apache-2.0')
url="https://github.com/elalish/manifold"
makedepends=('cmake' 'ninja' 'git' 'nanobind' 'pybind11' 'onetbb')
source=("https://github.com/elalish/manifold/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz")
sha256sums=('5b5bb677e819a73a7b4ac96bbf95d35120b2fc324bb22446a6b717a30bca82c0')

build() {
  local cmake_options=(
    -B build
    -G Ninja
    -S "$pkgname"-$pkgver
    -W no-dev
    -D CMAKE_BUILD_TYPE=None
    -D CMAKE_INSTALL_PREFIX=/usr
    -D MANIFOLD_PYBIND=ON
    -D MANIFOLD_PAR=ON
    -D MANIFOLD_TEST=OFF
  )

  cmake "${cmake_options[@]}"
  cmake --build build
}

package_manifold() {
  depends=('glibc' 'libgcc' 'libstdc++' 'nanobind' 'pybind11' 'onetbb')

  DESTDIR="$pkgdir" cmake --install build
  rm -r "$pkgdir"/usr/lib/python*
}

package_python-manifold3d() {
  depends=('glibc' 'libgcc' 'libstdc++' 'manifold')

  DESTDIR="$pkgdir" cmake --install build --component bindings
}
