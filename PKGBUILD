# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-zeep
pkgver=5.0.1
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
sha512sums=('8c7cb248b0cc9358843f1b6bf63170304f76c2731ff540cbc6b8b2cd1277522693de4a08d161c42a8360c22dc4988f031fa9d0fe3261eabaadb74bc94717506e')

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
