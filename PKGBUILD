# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-idna
pkgver=3.21
pkgrel=1
pkgdesc="Internationalized Domain Names in Applications (IDNA)"
arch=('any')
license=('BSD-3-Clause')
url="https://github.com/kjd/idna"
depends=('python')
makedepends=('git' 'python-build' 'python-installer' 'python-flit-core')
checkdepends=('python-pytest' 'python-hypothesis')
source=("git+https://github.com/kjd/idna.git#tag=v$pkgver")
sha512sums=('e19afa06efced23eb1448925a1c4cafda2f229a8c37965b12c0a307225907054bb4f33240a3cb09b71e0ddc74f940c5665ef882f8b9340e4d66b4b2f8a8c1b1e')

build() {
   cd idna
   python -m build --no-isolation --wheel
}

check() {
   cd idna
   pytest
}

package() {
   cd idna
   python -m installer --destdir="$pkgdir" dist/*.whl
   install -Dm644 LICENSE.md -t "$pkgdir"/usr/share/licenses/$pkgname/
}
