# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-aresponses
pkgver=3.1.0
pkgrel=1
pkgdesc="Asyncio http mocking. Similar to the responses library used for 'requests'"
url="https://github.com/aresponses/aresponses"
license=('MIT')
arch=('any')
depends=('python-aiohttp' 'python-pytest-asyncio')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-setuptools-scm' 'python-wheel')
checkdepends=('python-pytest' 'python-pytest-aiohttp')
source=("git+https://github.com/aresponses/aresponses.git#tag=$pkgver")
sha512sums=('1bb6c902bc1ee2c6b6bec279ffdb452c06e126f2de0a2d4f8789381975bc57877648c40b0aed14dae7fa2cd1472e782e3644ae24430a9fd1a22b05c835a08bc6')

build() {
  cd aresponses
  python -m build --wheel --no-isolation
}

check() {
  cd aresponses
  python -m venv --system-site-packages --without-pip test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest
}

package() {
  cd aresponses
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
