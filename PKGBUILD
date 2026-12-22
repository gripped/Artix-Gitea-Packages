# Maintainer: Antonio Rojas <arojas@archlinux.org>

_pyname=python-sbom
pkgname=python-python-sbom-backend
pkgver=0.1.2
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
sha512sums=('e3f4f7623d29e51354c3595795957ef3fc6be0ba65c24c2dac64c65806b97c1082556e3a108e77cd081f57e021f416e28710ffe31d68e08ef5aea5dc35be85b0')
b2sums=('a0177be600da6a03815670a5e0903ca28ccc3f94d9336b6ee533e9539b7b0d07e162324b5fa93666e00225da6427e298ccd707edff676c909c7973657e3be232')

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
