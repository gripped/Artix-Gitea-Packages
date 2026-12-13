# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-deepdiff
pkgver=9.3.0
pkgrel=1
pkgdesc="Deep Difference and Search of any Python object/data."
url="https://github.com/qlustered/deepdiff"
license=('MIT')
arch=('any')
depends=('python-orderly-set')
optdepends=('python-click: for cli'
            'python-tomli-w: for TOML support'
            'python-yaml: for YAML support'
            'python-clevercsv: for more robust CSV parsing'
            'python-orjson: for speed and memory optimized parsing')
makedepends=('python-build' 'python-flit-core' 'python-installer' 'git')
checkdepends=('python-pytest' 'python-pytest-benchmark' 'python-clevercsv' 'python-click' 'python-dateutil'
              'python-jsonpickle' 'python-numpy' 'python-tomli-w' 'python-yaml' 'python-orjson'
              'python-pydantic' 'python-pandas' 'python-polars' 'python-pytz' 'python-uuid6')
source=("git+https://github.com/qlustered/deepdiff.git#commit=2b523d41756c7cc1ddc84a1486fba1ddaa1a0778")
sha512sums=('17d400eea7932bf00f6320bb79a1b0de9d012204d6a1b526b6c02a296a364a832811e35a5e57461e70e74b4d7c64670e445234c9ae8d6fe388a1e6c325bd7ae1')

build() {
  cd deepdiff
  python -m build --wheel --no-isolation
}

check() {
  cd deepdiff
  pytest
}

package() {
  cd deepdiff
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
