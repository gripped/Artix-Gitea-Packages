# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-pytest-fixture-classes
pkgver=2.0.0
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
  python-installer
  python-uv-build
)
checkdepends=(
  python-httpx
  python-pytest-asyncio
)
optdepends=(
  'python-pytest-asyncio: async fixture support'
)
source=("git+https://github.com/zmievsa/pytest-fixture-classes.git#tag=$pkgver")
sha512sums=('50caf1f6c73d48e617031126895614e6df4424703fcf461e91562d98f12f2d0135f8bb29d50310858590374104635863522d505086ee15721a7203f81a7b61f8')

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
