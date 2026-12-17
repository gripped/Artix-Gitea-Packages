# Maintainer: Andrzej Giniewicz <gginiu@gmail.com>
# Contributor: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-xlsxwriter
pkgver=3.3.6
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
sha512sums=('5a7403e1f994dea002ef1ad1e9efc267af3303123d440b45b35577d899de947fcd614a75a94bfe02a5898e608e1690297de88f3d60f9f62a94c1a10c03cfcc88')
b2sums=('87224014ef39998578575c0cd618dfe65afc41b865358fbaceeac0008e86a0dc19262050e3cb3da57c4a6acc9630340b894d021cc6ec0566edc71ebd06582a2d')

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
