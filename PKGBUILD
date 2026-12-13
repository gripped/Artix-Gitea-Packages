# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-pytest-fixture-classes
pkgver=1.1.0
pkgrel=1
pkgdesc="Fixtures as classes that work well with dependency injection and type checkers"
arch=(any)
url="https://github.com/zmievsa/pytest-fixture-classes"
license=(MIT)
depends=(
  python
  python-pytest
  python-typing_extensions
)
makedepends=(
  git
  python-build
  python-hatchling
  python-installer
)
checkdepends=(
  python-pytest-asyncio
)
optdepends=(
  'python-pytest-asyncio: async fixture support'
)
source=("git+https://github.com/zmievsa/pytest-fixture-classes.git#tag=$pkgver")
sha512sums=('8dd41a0ddc29b338de70583eb3853461b8212533a9871b6237f2cd0039842660643058a65dcac0c57698ef6d201f4a285cf4e99e2c12fd33de4936952698584d')

build() {
  cd pytest-fixture-classes
  python -m build --wheel --no-isolation
}

check() {
  cd pytest-fixture-classes
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest
}

package() {
  cd pytest-fixture-classes
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 README.md -t "$pkgdir/usr/share/doc/$pkgname/"
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
}
