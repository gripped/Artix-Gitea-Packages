# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-fastbencode
pkgver=0.3.12
pkgrel=1
pkgdesc="Implementation of bencode with optional fast C extensions"
arch=(x86_64)
url="https://github.com/breezy-team/fastbencode"
license=(GPL-2.0-or-later)
depends=(
  glibc
  libgcc
  python
)
makedepends=(
  cython
  python-build
  python-installer
  python-setuptools-rust
  python-wheel
)
source=("$url/archive/v$pkgver/$pkgname-$pkgver.tar.gz")
b2sums=('29cd81c20b06e0af7591ff60e27d9e24c28b607352e41f7119089a2ab6777d2679d93c76a1f8f39bf08353c4b69afef9016801ddec2510c070cc270ca42d6979')

build() {
  cd ${pkgname#python-}-$pkgver
  python -m build --wheel --no-isolation
}

check() {
  cd ${pkgname#python-}-$pkgver
  python -m unittest discover -v
}

package() {
  cd ${pkgname#python-}-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
}
