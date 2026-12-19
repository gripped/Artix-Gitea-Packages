# Maintainer: David Runge <dvzrv@archlinux.org>

_name=pysequoia
pkgname=python-pysequoia
pkgver=0.1.37
pkgrel=1
pkgdesc="Provides OpenPGP facilities in Python through the Sequoia PGP library"
arch=(x86_64)
url="https://github.com/wiktor-k/pysequoia"
license=(Apache-2.0)
groups=(sequoia)
depends=(
  libgcc
  glibc
  python
)
makedepends=(
  clang
  python-build
  python-installer
  python-maturin
  python-wheel
)
source=($_name-$pkgver.tar.gz::$url/archive/v$pkgver.tar.gz)
sha512sums=('0059d59972281d3e0f1ab492dc777bb9af3809b50a880d6441c43937bae1994b18f3b1c646cc33444aac4e73b0b4cdaf778107cfaa4980e1edd2f9a4e8dd35e0')
b2sums=('2dabb537450f451e68307a113a5d649c5d64692d56b513dbcefc34b6860c06201d862091b289b8d14e9e624e33149ebeefd0fe6bf309740a6746158544fb49fc')

build() {
  cd $_name-$pkgver
  python -m build --wheel --no-isolation
}

package() {
  cd $_name-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 README.md -t "$pkgdir/usr/share/doc/$pkgname/"
}
