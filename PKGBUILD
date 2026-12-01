# Maintainer: Andrzej Giniewicz <gginiu@gmail.com>
# Contributor: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-xlsxwriter
pkgver=3.3.5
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
sha512sums=('a44b4c63214fd972ec6003f8a4a9374c8eb09712a041f8be400bd16f76ee4434f5a322a6a32d25bb303dcb5f838b8d8ab492e69bf61efceebf663763d1062cff')
b2sums=('0e33181a5a98964424df1612da02cca4a17ed509981be9217cdda45b043aa1e295498e0756e13c0b70937c9b811ad06b915dd15f7604ba1689060e4254bb5c25')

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
