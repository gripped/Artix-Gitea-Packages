# Maintainer: Antonio Rojas <arojas@archlinux.org>
# Contributor: Kyle Keen <keenerd@gmail.com>
# Contributor: Will Shanks <wsha dot code at g mail dot com>

_pyname=terminado
pkgname=python-$_pyname
pkgver=0.19.0
pkgrel=1
pkgdesc='Terminals served to term.js using Tornado websockets'
url='https://github.com/takluyver/terminado'
arch=(any)
license=(BSD-3-Clause)
depends=(
  python
  python-ptyprocess
  python-tornado
)
makedepends=(
  git
  python-build
  python-hatchling
  python-installer
)
checkdepends=(
  python-pytest
  python-pytest-timeout
)
source=(
  git+https://github.com/jupyter/terminado#tag=v$pkgver
)
sha256sums=('4c8ecdac6513178bd4e19ee7c9df24f0ed2f6c33b3b774607f7a8547677d4044')

build() {
  cd $_pyname
  python -m build --wheel --no-isolation
}

check() {
  cd $_pyname
  PYTHONPATH="$PWD" \
  pytest -v -W ignore::pytest.PytestUnraisableExceptionWarning
}

package() {
  cd $_pyname
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
