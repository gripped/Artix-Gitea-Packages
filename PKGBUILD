# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-json-logger
pkgver=4.2.0
pkgrel=1
pkgdesc='A python library adding a json log formatter'
arch=('any')
license=('BSD-2-Clause')
url='https://github.com/nhairs/python-json-logger'
depends=('python')
makedepends=('git'
             'python-build'
             'python-installer'
             'python-setuptools')
checkdepends=('python-freezegun'
              'python-pytest')
source=("git+https://github.com/nhairs/python-json-logger.git#tag=v$pkgver")
sha512sums=('79611b11160c9fcb034aa3fb615bc94e0e8abaeff08dcf1a1db892d4800434b75a36e71726d691d4821db6c525c2adfb60fe7118f2775429ba20fca4ae271e9a')

build() {
  cd python-json-logger
  python -m build --wheel --no-isolation
}

check() {
  cd python-json-logger
  PYTHONPATH=src pytest
}

package() {
  cd python-json-logger
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}

# vim:set ts=2 sw=2 et:
