# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-kdl-py
pkgver=1.5.2
pkgrel=1
pkgdesc='A parser for the KDL language'
arch=('any')
url='https://github.com/tabatkins/kdlpy'
license=('MIT')
depends=('python')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel')
checkdepends=('python-pytest')
source=("git+https://github.com/tabatkins/kdlpy.git#tag=v$pkgver")
sha512sums=('09a333fa021c211591eb11e77f0f3e68196609b0c0456f192726f3f657fd63a3d5cae1df571167a0998a214f1f552ddbe1c125ccc2820a2747239988a98297d4')

build() {
  cd kdlpy
  python -m build --wheel --no-isolation
}

check() {
  cd kdlpy
  python -m pytest
}

package() {
  cd kdlpy
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
}
