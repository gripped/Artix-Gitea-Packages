# Maintainer: Morten Linderud <foxboron@archlinux.org>
# Contributor: icasdri <icasdri at gmail dot com>
# Contributor: hexchain <i@hexchain.org>

pkgname=python-mypy_extensions
pkgver=1.2.0
pkgrel=1
pkgdesc='Experimental type system extensions for programs checked with the mypy typechecker'
url="http://www.mypy-lang.org/"
arch=('any')
license=('MIT')
depends=('python')
makedepends=('python-build' 'python-installer' 'python-wheel' 'python-flit-core')
source=("$pkgname-$pkgver.tar.gz::https://pypi.org/packages/source/m/mypy_extensions/mypy_extensions-$pkgver.tar.gz")
sha256sums=('c6e275a07f1c2fc096b62940452d0eaa3f3af7de45d704787866240a7c6d5a51')

prepare() {
  cd "mypy_extensions-$pkgver"
  # Remove upper bound on flit-core allowing version 4
  sed -i 's/,<4//' pyproject.toml
}

build() {
    cd "mypy_extensions-$pkgver"
    python -m build --wheel --no-isolation
}

package() {
    cd "mypy_extensions-$pkgver"
    python -m installer --destdir="$pkgdir" dist/*.whl
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
