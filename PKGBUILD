# Maintainer: David Runge <dvzrv@archlinux.org>
# Maintainer: Christian Heusel <gromit@archlinux.org>

_name=pyproject-api
pkgname=python-pyproject-api
pkgver=1.14.2
pkgrel=1
pkgdesc="API to interact with the python pyproject.toml based projects"
arch=(any)
url="https://github.com/tox-dev/pyproject-api"
license=(MIT)
depends=(
  python
  python-packaging
)
makedepends=(
  python-build
  python-hatch-fancy-pypi-readme
  python-hatch-vcs
  python-hatchling
  python-installer
  python-python-sbom
  python-python-sbom-backend
  python-wheel
)
checkdepends=(
  python-pytest
  python-pytest-mock
  python-virtualenv
)
source=($_name-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz)
sha512sums=('0ea581d7ae6be66287f58fb402968158b684d0b583de7513ffa3a41fec847dbe01beff858d12961296fb832338daa8778331929ab2d73b562949a058ee767931')
b2sums=('c56a3106ac043fdaae2a92f08a5495e630d86c58d9fdcb273898b35478ecef6c50ba9a0170b4d25e993876bd2d156a989a8e3c5fbc8c0fb708cbd664c0c5c190')

build() {
  cd $_name-$pkgver
  SETUPTOOLS_SCM_PRETEND_VERSION=$pkgver python -m build --wheel --no-isolation
}

check() {
  local pytest_options=(
    -vv
    --deselect tests/pyproject_api/test_backend.py::test_reused_process_non_serializable_exit
  )

  cd $_name-$pkgver
  PYTHONPATH=src pytest "${pytest_options[@]}"
}

package() {
  cd $_name-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
}
