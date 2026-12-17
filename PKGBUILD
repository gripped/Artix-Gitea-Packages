# Maintainer: Antonio Rojas <arojas@archlinux.org>

_pyname=python-sbom
pkgname=python-python-sbom-backend
pkgver=0.1.1
pkgrel=1
pkgdesc='Add a PEP 770 software bill of materials (SBOM) to each wheel.'
arch=(any)
url='https://python-sbom.readthedocs.io/'
license=(MIT)
depends=(
  python
)
makedepends=(
  git
  python-build
  python-installer
  python-uv-build
)
checkdepends=(
  python-flit-core
  python-pytest
  python-pytest-mock
)
source=(
  git+https://github.com/tox-dev/python-sbom#tag=python-sbom-backend/$pkgver
)
sha512sums=('f643059bf50b281c4135dc58b3915cca687061ec010a046b46ea319713ac976b4ccb5c35f16f4ea93854bd018d82d0935b59446cf9054240e18dc87f27e348d1')
b2sums=('62c83342ab626088f37bbaa912ff52dbbe66867c221aeb05128a305f5817e90d37ed2524f5a01750e8d51847e7bcc01157130a5102167e05589ca50c28feda9f')

build() {
  cd $_pyname/python-sbom-backend

  python -m build --wheel --no-isolation
}

check() {
  cd $_pyname/python-sbom-backend
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest -v
}

package() {
  cd $_pyname/python-sbom-backend
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
