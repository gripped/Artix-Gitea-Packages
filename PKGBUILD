# Maintainer: David Runge <dvzrv@archlinux.org>

pkgname=python-ulid
pkgver=4.2.0
pkgrel=1
pkgdesc="ULID implementation for Python"
arch=(any)
url="https://github.com/mdomke/python-ulid"
license=(MIT)
depends=(python)
makedepends=(
  python-build
  python-hatch-fancy-pypi-readme
  python-hatch-vcs
  python-hatchling
  python-installer
  python-wheel
)
checkdepends=(
  python-freezegun
  python-pydantic
  python-pytest
  python-sqlalchemy
  python-sqlmodel
)
optdepends=(
  'python-pydantic: for pydantic integration'
  'python-sqlalchemy: for sqlalchemy integration'
)
source=($pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz)
sha512sums=('c7046c88a73b59e99d31ea1d4f2a9086c767fd446af54c743a5c489c79acc03b03e1f3ebe891bf454e7906c2ff0ac9ffa9cf58a8edeb8614dd8965f2dd4d6faf')
b2sums=('2f1bbea98e16918e0d981fbe49ed92d6df28ab86f516e9501b0e9405bfafcca608c2c313d822115db93d71e8131e07aa50560a2602881d64b603bbe69fcf2d5e')

build() {
  cd $pkgname-$pkgver
  SETUPTOOLS_SCM_PRETEND_VERSION=$pkgver python -m build --wheel --no-isolation
}

check() {
  local pytest_options=(
    -vv
  )
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")

  cd $pkgname-$pkgver
  # install to temporary location, as importlib is used
  python -m installer --destdir=test_dir dist/*.whl
  export PYTHONPATH="$PWD/test_dir/$site_packages:$PYTHONPATH"
  pytest "${pytest_options[@]}"
}

package() {
  cd $pkgname-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
  install -vDm 644 {CHANGELOG,README}.rst -t "$pkgdir/usr/share/doc/$pkgname/"
}
