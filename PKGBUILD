# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-hyperframe
pkgver=6.2.0
pkgrel=1
pkgdesc="HTTP/2 framing layer for Python"
arch=('any')
license=('MIT')
url="https://hyper.rtfd.org"
depends=('python')
makedepends=('git' 'python-setuptools' 'python-setuptools-scm' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-pytest')
source=("git+https://github.com/python-hyper/hyperframe.git#tag=v$pkgver")
sha512sums=('51c8f1b18632a1ce595ce702907cec9f507977bbf1b4c7381a563f2ada9b40a3d022e54df6aee01386d5b40dd452d83348aacf1fd3804829ad6244b6c9b8d158')

build() {
  cd hyperframe
  python -m build --wheel --no-isolation
}

check() {
  cd hyperframe
  PYTHONPATH="$PWD/src" pytest
}

package() {
  cd hyperframe
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
