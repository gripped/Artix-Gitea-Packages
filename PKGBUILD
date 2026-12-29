# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-gherkin
pkgver=43.0.0
pkgrel=1
pkgdesc="A parser and compiler for the Gherkin language"
arch=('any')
url="https://github.com/cucumber/gherkin"
license=('MIT')
depends=(
  'python'
  'python-typing_extensions'
)
makedepends=(
  'python-build'
  'python-installer'
  'python-uv-build'
  'python-wheel'
)
checkdepends=('python-pytest')
source=("$url/archive/v$pkgver/$pkgname-$pkgver.tar.gz"
        'uv-build-0.14.diff::https://github.com/cucumber/gherkin/commit/360f068b969b503c659a313835f991498b97fc91.diff')
b2sums=('80ddea19596b85e674976b91646384fabe0ad59b82b0ec2b3c71fadcc101f966d725c3393c5d9b86f437a2d786ef48283e1279780fdbbbbd3ba67e4ac9f9086e'
        'b10b286a839d8f5385876bf46c9ad336ce7e6d958773188b74b9ceddbaaa667afe14bb7e4e9bae84f2a823ee254296350a83eef126ee8b78f34bd93ca2c2fa12')

prepare() {
  cd "${pkgname#python-}-$pkgver"
  # Allow the packaged uv_build 0.14; fixed upstream in 43.1.2.
  patch -Np1 -i ../uv-build-0.14.diff
}

build() {
  cd "${pkgname#python-}-$pkgver/python"
  python -m build --wheel --no-isolation
}

check() {
  cd "${pkgname#python-}-$pkgver/python"
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest
}

package() {
  cd "${pkgname#python-}-$pkgver/python"
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
