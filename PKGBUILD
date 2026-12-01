# Maintainer: David Runge <dvzrv@archlinux.org>
# Maintainer: Christian Heusel <gromit@archlinux.org>

pkgname=python-cron-converter
pkgver=2.0.3
pkgrel=1
pkgdesc="Cron string converter for Python"
arch=(any)
url="https://github.com/Sonic0/cron-converter"
license=(MIT)
depends=(
  python
  python-dateutil
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-wheel
)
source=("$pkgname::git+$url.git#tag=v$pkgver")
sha512sums=('8bf9de69385ecfd0260a66d44f8964ac7a3abe4a009e89a56f36b453656a5338b0ef03c3b0e4a816d4efee747bc92c6ffbb24dac4e40757cdfb6b579b281d6e8')
b2sums=('1077ebe8329f26a58e6c035c2001a607fc8be8f59f1efadf4291c985383de96a44eebbf49015071abb45e25ee5528a1fa4dcae28ac0f595d166760a4edee6bfa')

build() {
  cd $pkgname
  python -m build --wheel --no-isolation
}

check() {
  cd $pkgname
  python -m unittest discover -v tests/unit
  python -m unittest discover -v tests/integration
}

package() {
  cd $pkgname
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
}
