# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-railroad-diagrams
pkgver=4.0.2
pkgrel=1
pkgdesc="Generate SVG railroad syntax diagrams, like on JSON.org."
url="https://github.com/tabatkins/railroad-diagrams"
license=('MIT')
arch=('any')
depends=('python' 'python-kdl-py')
makedepends=('git' 'python-build' 'python-installer' 'python-wheel' 'python-uv-build')
checkdepends=('python-pytest')
source=("git+https://github.com/tabatkins/railroad-diagrams.git#tag=v$pkgver")
sha512sums=('9418b142443c06c1dc595693d4e3ea9720c29e38913d24917090a0de3cd2cb98e2b5a9fa2ca5877222f96b90422bc56f58630bcae819592dd103e1fd8094f761')

build() {
  cd railroad-diagrams
  python -m build --wheel --no-isolation
}

check() {
  cd railroad-diagrams
  python -m pytest
}

package() {
  cd railroad-diagrams
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
