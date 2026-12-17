# Maintainer: Jakub Klinkovský <lahwaacz at archlinux dot org>

_name=base58
pkgname=python-$_name
pkgver=2.2.0
pkgrel=1
pkgdesc="Base58 and Base58Check implementation compatible with what is used by the bitcoin network"
arch=(any)
url="https://github.com/keis/base58"
license=(MIT)
depends=(python)
makedepends=(
  python-build
  python-installer
  python-setuptools
  python-wheel
)
source=($pkgname-$pkgver.tar.gz::$url/archive/v$pkgver.tar.gz)
b2sums=('1084abd3d3405cebc90a0bdfb247e38eb7498226abfac3ba4f915e3fbc29cc7869d75ddee20b13048ee5d5199f797427a8266886acbd11f767e596613d0c72ef')

build() {
  cd $_name-$pkgver
  python -m build --wheel --no-isolation
}

package() {
  cd $_name-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 COPYING -t "$pkgdir"/usr/share/licenses/$pkgname/
}
