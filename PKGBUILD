# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-aiounittest
pkgver=1.6.0
pkgrel=1
pkgdesc="Test asyncio code more easily"
url="https://github.com/kwarunek/aiounittest"
license=('MIT')
arch=('any')
depends=('python-wrapt')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools')
checkdepends=('python-pytest')
source=("git+https://github.com/kwarunek/aiounittest.git#tag=$pkgver")
sha512sums=('034c9655863b60f1540f11f24e9280fd04272c1e0c79cd674bad4217ebeb2829c6cdf5047a031d810a3129b7b4a0e5c049d5015718365c7ead442a51591149be')

build() {
  cd aiounittest
  python -m build --wheel --no-isolation
}

check() {
  cd aiounittest
  PYTHONPATH=. pytest
}

package() {
  cd aiounittest
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
