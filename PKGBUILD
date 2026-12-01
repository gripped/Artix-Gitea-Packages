# Maintainer: David Runge <dave@sleepmap.de>
# Maintainer: Daniel M. Capella <polyzen@archlinux.org>
# Contributor: Carsten Feuls <archlinux@carstenfeuls.de>

pkgname=python-vobject
_name=${pkgname#python-}
pkgver=0.9.10
pkgrel=1
pkgdesc='Module for parsing and generating vCard and vCalendar files'
arch=(any)
url=http://py-vobject.github.io
license=(Apache-2.0)
depends=(
  python
  python-dateutil
  python-pytz
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-wheel
)
source=(
  "git+https://github.com/py-vobject/vobject.git#tag=v$pkgver"
  0001-remove-six.patch
)
b2sums=('0b44fad87e3aff6341ad34d78f5bc94ea38ccb44da74f8af36744e183e973a4529e937202b749b5695db70a323ffc2dbe7cc3e12d00a13c9a617bc722016c6e3'
        '062db5637a7bd41a2a084695c04c304eddf16323a9d38e06431651c45765630da5dd72298911d849a4da131ad85ed9209439cff093d8f9b4113d73190138385d')

prepare() {
  cd "$_name"
  patch --forward --strip=1 --input=../0001-remove-six.patch
}

build() {
  cd "$_name"
  python -m build --wheel --skip-dependency-check --no-isolation
}

check() {
  cd "$_name"
  python tests.py
}

package() {
  cd "$_name"
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 {ACKNOWLEDGEMENTS.txt,README.md} \
    -t "$pkgdir"/usr/share/$pkgname
}
