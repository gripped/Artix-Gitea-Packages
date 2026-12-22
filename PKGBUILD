# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-hyperframe
pkgver=6.2.1
pkgrel=1
pkgdesc="HTTP/2 framing layer for Python"
arch=('any')
license=('MIT')
url="https://hyper.rtfd.org"
depends=('python')
makedepends=('git' 'python-setuptools' 'python-setuptools-scm' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-pytest')
source=("git+https://github.com/python-hyper/hyperframe.git#tag=v$pkgver")
sha512sums=('a73d1f5b6ae7d036f8f3cc202009297ccd4ecb79f6b826f1e4623a2fa4c36a0a19827b5e3120dada38fdf7272903b8d624b5ab6d5952d0f1fa2dbcd750082038')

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
