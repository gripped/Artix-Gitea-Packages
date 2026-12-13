# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-zeep
pkgver=5.0.0
pkgrel=1
pkgdesc="A fast and modern Python SOAP client"
arch=('any')
license=('MIT')
url="https://docs.python-zeep.org"
depends=('python-attrs' 'python-isodate' 'python-lxml' 'python-platformdirs' 'python-requests'
         'python-requests-toolbelt' 'python-requests-file')
makedepends=('git' 'python-setuptools' 'python-wheel' 'python-build' 'python-installer')
checkdepends=('python-pytest' 'python-freezegun' 'python-pretend'
              'python-requests-mock' 'python-pytest-httpx' 'python-pytest-asyncio'
              'python-httpx' 'python-packaging' 'python-xmlsec')
optdepends=('python-httpx: async transport support'
            'python-packaging: async transport support'
            'python-xmlsec: WS-Security signature support')
source=("git+https://github.com/mvantellingen/python-zeep.git#tag=$pkgver")
sha512sums=('a7c3128e58e90986f8ae0e18d9b1ffd9f672008da2d8e32017c531ed8400dbdd3fe524e5ecfdca8e4c8d2c55403b6aab561f09ccd9c4c8c07735ae66442d6701')

build() {
  cd python-zeep
  python -m build --wheel --no-isolation
} 

check() {
  cd python-zeep
  PYTHONPATH="$PWD"/build/lib pytest
}

package() {
  cd python-zeep
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
