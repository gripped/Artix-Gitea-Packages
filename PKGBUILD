# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-pytest-httpx
pkgver=1.0.0
pkgrel=1
pkgdesc='Send responses to httpx2 and httpx'
arch=('any')
license=('MIT')
url='https://colin-b.github.io/pytest_httpx'
depends=('python-pytest')
optdepends=('python-httpx: for httpx support'
            'python-httpx2: for httpx2 support')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools-scm' 'python-wheel')
checkdepends=('python-httpx' 'python-httpx2' 'python-pytest-asyncio' 'python-pytest-cov')
source=("git+https://github.com/Colin-b/pytest_httpx.git#tag=$pkgver")
sha512sums=('75184ba960258b92717dded569c73b52b827f3f110db04473e00c13054a386bf80bf380481eb7a6e820ec44b257d725daf387d52ec668e2e97f7caa43f2effc9')

build() {
  cd pytest_httpx
  python -m build --wheel --no-isolation
}

check() {
  cd pytest_httpx
  python -m venv --system-site-packages --without-pip "$srcdir/venv"
  "$srcdir/venv/bin/python" -m installer dist/*.whl
  # Upstream's 100% target spans several backend-isolated tox environments.
  "$srcdir/venv/bin/python" -m pytest --no-cov
}

package() {
  cd pytest_httpx
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -D -m644 LICENSE.txt -t "$pkgdir/usr/share/licenses/$pkgname"
}

# vim:set ts=2 sw=2 et:
