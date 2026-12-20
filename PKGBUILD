# Maintainer: Andrzej Giniewicz <gginiu@gmail.com>
# Contributor: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-xlsxwriter
pkgver=3.3.7
pkgrel=1
pkgdesc='A Python module for creating Excel XLSX files'
arch=(any)
url='https://github.com/jmcnamara/XlsxWriter'
license=(BSD-2-Clause)
depends=(python)
makedepends=(
  git
  python-build
  python-installer
  python-wheel
  python-setuptools
)
source=("$pkgname::git+$url#tag=RELEASE_$pkgver")
sha512sums=('2b115344424b85cc999764ef8fa2f8e757ac0afdec9387c95031f1b99c45b130f1a1b5317749ff4e640bce30dff614ce11c977b98f8b8623443a3b2dd9b81d67')
b2sums=('7a301bb439d954d0463d09b44af72609a3da7a16b785d06748b65db7849c1afe402a53f668f4e2cd5616a256327204a4c51f0951be4e975db32501f2c46ea242')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  python -m unittest discover
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE.txt
}
