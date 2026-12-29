# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-syrupy
pkgver=8.0.2
pkgrel=1
pkgdesc="Pytest Snapshot Test Utility"
arch=('any')
license=('MIT')
url="https://github.com/syrupy-project/syrupy"
depends=('python-pytest')
makedepends=('git' 'python-build' 'python-hatchling' 'python-installer')
checkdepends=('python-attrs' 'python-hypothesis' 'python-numpy' 'python-pandas' 'python-pillow' 'python-pixelmatch' 'python-pydantic' 'python-pytest-xdist')
optdepends=(
  'python-attrs: attrs serializer plugin'
  'python-numpy: NumPy serializer plugin'
  'python-pandas: pandas serializer plugin'
  'python-pydantic: Pydantic serializer plugin'
  'python-pillow: Pillow support for visual PNG snapshots'
  'python-pixelmatch: visual PNG snapshot extension'
)
source=("git+https://github.com/syrupy-project/syrupy.git#tag=v$pkgver")
sha512sums=('6a599ef25ff04eaa561f0f2661cd6fbf20773f99ebc39c85d6b9c2d7d5f62ec91626105478306c58e7298cfd02d24e6f8f8a18f76473c064325cd04971e00c12')

build() {
  cd syrupy
  python -m build -nw
}

check() {
  cd syrupy
  python -m venv tmpenv --system-site-packages
  tmpenv/bin/python -m installer dist/*.whl
  tmpenv/bin/python -m pytest
}

package() {
  cd syrupy
  python -m installer -d "$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
