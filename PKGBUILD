# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-railroad-diagrams
pkgver=4.0.0
pkgrel=1
pkgdesc="Generate SVG railroad syntax diagrams, like on JSON.org."
url="https://github.com/tabatkins/railroad-diagrams"
license=('MIT')
arch=('any')
depends=('python' 'python-kdl-py')
makedepends=('git' 'python-build' 'python-installer' 'python-wheel' 'python-setuptools')
checkdepends=('python-pytest')
source=("git+https://github.com/tabatkins/railroad-diagrams.git#tag=v$pkgver")
sha512sums=('d3a5410faf172aee10629918a904d83e6b4e9a633a4134e37baedd5851e90ca37891cb12e721e406d5d6551202c04d17d5a3876850fae56a88f740147c3bbdb8')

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
