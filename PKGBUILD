# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Maxime Schmitt <maxime.schmitt91@gmail.com>

pkgname=nvtop
pkgver=4.0.0
pkgrel=1
pkgdesc="GPUs process monitoring for AMD, Intel and NVIDIA"
arch=('x86_64')
url="https://github.com/Syllo/nvtop"
license=('GPL-3.0-or-later')
depends=('ncurses' 'libudev')
makedepends=('git' 'cmake' 'libdrm')
checkdepends=('gtest' 'procps-ng')
source=("git+https://github.com/Syllo/nvtop.git#tag=$pkgver"
        'nvtop-fix-tests.patch')
sha512sums=('d683b8ecfc50bfb72e583afec9b372508163368eb3bc08a29653af3d867a435d87b0843256b565ebccb3cc196825bdd0fc656c6244bde9cfa819b1f0f54975c5'
            '60fec6640847688dd70455ab09a9b4c85d3effa4d1bad6a6fc1c659fd1c8a01078d266c292cfe045b2340a7a1321f80fe3df7b880c7ec447ada874db950dc6fe')

prepare() {
  cd $pkgname
  patch -Np1 -i ../nvtop-fix-tests.patch
}

build() {
  cd $pkgname

  cmake -DCMAKE_INSTALL_PREFIX=/usr -DNVIDIA_SUPPORT=ON -DAMDGPU_SUPPORT=ON -DBUILD_TESTING=ON .
  make
}

check() {
  ctest --test-dir $pkgname --output-on-failure
}

package() {
  cd $pkgname

  make DESTDIR="$pkgdir/" install
}
