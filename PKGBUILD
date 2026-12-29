# Maintainer: David Runge <dvzrv@archlinux.org>

pkgname=python-annotated-types
_name=${pkgname#python-}
pkgver=0.9.0
pkgrel=1
pkgdesc="Reusable constraint types to use with typing.Annotated"
arch=(any)
url="https://github.com/annotated-types/annotated-types"
license=(MIT)
depends=(python)
makedepends=(
  python-build
  python-hatchling
  python-installer
)
checkdepends=(
  python-pytest
  python-pytest-mock
  python-pytest-sugar
)
source=($_name-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz)
sha512sums=('174c8d5e1c73086b51fcf5afcbbe774eed7ae596fcb0dd04a32c97cf24b1e380a183206bd81f93064a48a48e31f3dd675b74652d04e2a890a4ff3c213407754e')
b2sums=('68599b0dbfe0d0df9d85925d27a319e7dbbbc116fa8a889910310d35992716caf43a67779e4c1259e8185e154973ea1daf7160f5ef35ad9572e638e3242e3c81')

build() {
  cd $_name-$pkgver
  python -m build --wheel --no-isolation
}

check() {
  cd $_name-$pkgver
  pytest -vv
}

package() {
  cd $_name-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
  install -vDm 644 README.md -t "$pkgdir/usr/share/doc/$pkgname/"
}
