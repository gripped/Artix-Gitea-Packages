# Maintainer: David Runge <dave@sleepmap.de>
# Maintainer: Daniel M. Capella <polyzen@archlinux.org>
# Contributor: Carsten Feuls <archlinux@carstenfeuls.de>

pkgname=python-vobject
_name=${pkgname#python-}
pkgver=0.9.13
pkgrel=1
pkgdesc='Module for parsing and generating vCard and vCalendar files'
arch=(any)
url=http://py-vobject.github.io
license=(Apache-2.0)
depends=(
  python
  python-dateutil
  python-pytz
  python-tzdata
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
b2sums=('7decb3d12d7f5cce72bdace5cf592e7a024fc096ae8bfaf991becd28605bfb10b97024c828099a221a76e4c60cffbd305acc07259d4d4f446473fb27697a99d6'
        '9cef0f58132a790d103b141a5568d2161553c7f3a4523aec01524d2c941967f84c5c873f5defad09ff30e440a7aa0da917d4bb02ed50b5dbb2ef29703b56be82')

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
