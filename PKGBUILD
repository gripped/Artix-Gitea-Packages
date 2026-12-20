# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-testresources
pkgver=2.2.0
pkgrel=1
pkgdesc="Testresources, a pyunit extension for managing expensive test resources"
arch=('any')
license=('Apache-2.0' 'BSD-3-Clause')
url="https://launchpad.net/testresources"
depends=('python')
makedepends=('git' 'python-build' 'python-hatch-vcs' 'python-hatchling' 'python-installer' 'python-wheel')
checkdepends=('python-fixtures' 'python-testtools')
source=("git+https://github.com/testing-cabal/testresources.git#tag=$pkgver")
sha512sums=('76da8f496e8394f6e6029dd93403b0eda064940f8690083533733d95b09b75935981e4509488147a8d78509fa85787d67b62f8010cba829c7a820235e6be7913')

build() {
  cd testresources
  python -m build --wheel --no-isolation
}

check() {
  cd testresources
  python -m testtools.run tests.test_suite
}

package() {
  cd testresources
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 COPYING -t "$pkgdir"/usr/share/licenses/$pkgname/
}
