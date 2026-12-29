# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Clément Démoulins <clement@archivel.fr>
# Contributor: Fazlul Shahriar <fshahriar@gmail.com>

_pkgname=coveragepy
pkgname=python-coverage
pkgver=7.18.1
pkgrel=1
pkgdesc="A tool for measuring code coverage of Python programs"
arch=('x86_64')
url="https://coverage.readthedocs.io/en/latest/"
license=('Apache-2.0')
depends=('glibc' 'python')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel' 'python-pytest' 'python-pytest-xdist' 'python-flaky' 'python-hypothesis')
source=("git+https://github.com/nedbat/coveragepy.git#tag=$pkgver")
sha512sums=('576d9a6dd2302840c0cf72a4c37f0a081aec078448bf01174538f065feab29115490c13669aa7358902bd4aa6d94fac6806df68c7f551e5dc720782fc0f1f302')
b2sums=('eaff6a21fcbaea4123f0d81b0ea1c3582fb0f367ff451867237fb6a39371cfc5df42da83a559be2597d0a15d753cddac8c2ae90b89fed2e0e753cf3492b451f2')

build() {
  cd $_pkgname
  python -m build --wheel --no-isolation
}

check() {
  cd $_pkgname
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python setup.py --quiet build_ext --inplace
  test-env/bin/python tools/igor.py zip_mods
  PATH="$PWD/test-env/bin:$PATH" test-env/bin/python tools/igor.py test_with_core ctrace tests/
}

package() {
  cd $_pkgname
  python -m installer --destdir="$pkgdir" dist/*.whl
}
