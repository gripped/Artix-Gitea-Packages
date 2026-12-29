# Maintainer: Chih-Hsuan Yen <yan12125@archlinux.org>
# Adopted from aur/python-jsonpath-ng, original contributors:
# Contributor: Paul Irofti <paul@irofti.net>

pkgname=python-jsonpath-ng
pkgver=1.11.0
pkgrel=1
pkgdesc="JSONPath for Python that aims to be standard compliant"
arch=('any')
url="https://github.com/h2non/jsonpath-ng"
license=('Apache-2.0')
depends=('python')
makedepends=(
  'git'
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-wheel'
)
checkdepends=(
  'python-hypothesis'
  'python-pytest'
)
source=("git+$url.git#tag=v$pkgver")
b2sums=('df785ef7a773b35fe03e00d239aa8c314cdb5cb54632f1e5839e44e0531056df3095a1b9958c2ff53e9603be748bf0758c12709e0a53711882f2336effb3822e')

build() {
  cd "${pkgname#python-}"
  python -m build --wheel --no-isolation
}

check() {
  cd "${pkgname#python-}"
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  # Benchmarks require pytest-codspeed, which is not packaged
  test-env/bin/python -m pytest --ignore=tests/benchmarks
}

package() {
  cd "${pkgname#python-}"
  python -m installer --destdir="$pkgdir" dist/*.whl
}
