# Maintainer: Bruno Pagani <archange@archlinux.org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>
# Contributor: Andrzej Giniewicz <gginiu@gmail.com>
# Contributor: Sebastien Binet <binet@cern.ch>

pkgname=python-pytables
_pkgname=PyTables
pkgver=3.12.0
pkgrel=1
pkgdesc="A Python package to manage extremely large amounts of data"
arch=(x86_64)
url="https://www.pytables.org"
license=(BSD-3-Clause)
depends=(
  blosc2
  bzip2
  glibc
  hdf5
  lzo
  python
  python-numexpr
  python-numpy
  python-packaging
  python-py-cpuinfo
)
makedepends=(
  cython
  git
  python-blosc2
  python-build
  python-installer
  python-setuptools
  python-wheel
)
source=(
  "git+https://github.com/PyTables/PyTables.git#tag=v$pkgver"
  "git+https://github.com/Blosc/c-blosc.git"
  "git+https://github.com/Blosc/hdf5-blosc.git"
)
b2sums=('e424c5924f6b55bcab0712529aeaca9bdf4be86ece5f587d083b8e14552915d79fbd8caf250a66db599a2974b4eab290e1555173076ee7e6efa594f82198a907'
        'SKIP'
        'SKIP')

prepare() {
  cd $_pkgname
  git submodule init
  git config submodule.c-blosc.url ../c-blosc
  git config submodule.hdf5-blosc.url ../hdf5-blosc
  git -c protocol.file.allow=always submodule update
}

build() {
  cd $_pkgname
  export CFLAGS="$CFLAGS -std=gnu11"
  python -m build --wheel --no-isolation --skip-dependency-check
}

package() {
  cd $_pkgname
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE.txt
}
