# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-pytest-fixture-classes
pkgver=2.0.1
pkgrel=1
pkgdesc="Typed factory fixtures for pytest with dependency injection and editor support"
arch=(any)
url="https://github.com/zmievsa/pytest-fixture-classes"
license=(MIT)
depends=(
  python
  python-pytest
)
makedepends=(
  git
  python-build
  python-hatchling
  python-installer
)
checkdepends=(
  python-httpx
  python-pytest-asyncio
)
optdepends=(
  'python-pytest-asyncio: async fixture support'
)
source=("git+https://github.com/zmievsa/pytest-fixture-classes.git#tag=$pkgver")
sha512sums=('bf5e0f6f8506888056f46a21cfad97b9f2768dc34449f4943a3ad1d79658479d780a0a3b6d16db12415d4254a044f748ebff367bf9320718f25843009eb99071')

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
