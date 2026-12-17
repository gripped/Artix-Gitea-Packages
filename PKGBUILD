# Maintainer: Antonio Rojas <arojas@archlinux.org>

_pyname=turbohtml
pkgname=python-turbohtml
pkgver=1.17.3
pkgrel=1
pkgdesc='A fast, fully typed HTML toolkit for Python'
arch=(x86_64)
url='https://turbohtml.readthedocs.io/'
license=(MIT)
depends=(
  glibc
  python
)
makedepends=(
  git
  meson-python
  python-build
  python-installer
  python-python-sbom
  python-python-sbom-backend
)
checkdepends=(
  python-pytest
  python-pytest-codspeed
)
source=(
  git+https://github.com/tox-dev/turbohtml#tag=$pkgver
)
sha256sums=('7bcaff04b92a7e01993da4832df85a6abcf04d1795a0b02a614e32dcf059fb13')

prepare() {
  cd $_pyname
  sed -e '/ninja/d' -e '/patchelf/d' -i pyproject.toml
}

build() {
  cd $_pyname
  python -m build --wheel --no-isolation
}

check() {
  cd $_pyname
#  needs an insane amount of submodules
#  python -m venv --system-site-packages test-env
#  test-env/bin/python -m installer dist/*.whl
#  test-env/bin/python -m pytest -v
}

package() {
  cd $_pyname
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
