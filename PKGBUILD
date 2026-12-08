# Maintainer: David Runge <dvzrv@archlinux.org>

pkgname=python-humanfriendly
pkgver=10.1
pkgrel=1
pkgdesc="Human friendly input/output for text interfaces using Python"
arch=(any)
url="https://github.com/xolox/python-humanfriendly"
license=(MIT)
depends=(python)
makedepends=(
  python-build
  python-installer
  python-setuptools
  python-wheel
)
checkdepends=(
  python-docutils
)
source=($pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz)
sha512sums=('b0305d31e811098dde6ee44a2af1b524f5db69321c034e9e4d9df463c8fb5d4f0826650675941784a96c1743d99bc508fd2101651c065bdbe829c2efb260622c')
b2sums=('69e021ef80dbdaddd09932b806729031569fc0bd28b61894e158cb92e116a17ff315ee088f2418b45a00f8f96eee557909f71a080c5fef0877a66e33b6d21b62')

prepare() {
  # replace use of mock with unittest.mock: https://github.com/xolox/python-humanfriendly/issues/62
  # disable tests requiring even more dead capturer project
  sed -e 's/from mock import/from unittest.mock import/;s/test_terminal_cap/off_test_terminal_cap/; s/test_prompt_for_conf/off_test_prompt_for_conf/; s/test_generate_warning/off_test_generate_warning/' -i $pkgname-$pkgver/${pkgname#python-}/tests.py
}

build() {
  cd $pkgname-$pkgver
  python -m build --wheel --no-isolation
}

check() {
  cd $pkgname-$pkgver
  python -m unittest discover -v ${pkgname#python-}/
}

package() {
  cd $pkgname-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 {CHANGELOG,README}.rst -t "$pkgdir/usr/share/doc/$pkgname/"
  install -vDm 644 LICENSE.txt -t "$pkgdir/usr/share/licenses/$pkgname/"
}
