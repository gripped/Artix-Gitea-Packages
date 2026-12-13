# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-poetry-dynamic-versioning
pkgver=1.10.2
pkgrel=1
pkgdesc='Plugin for Poetry to enable dynamic versioning based on VCS tags'
arch=(any)
url='https://github.com/mtkennerly/poetry-dynamic-versioning'
license=(MIT)
depends=(
  python
  python-dunamai
  python-tomlkit
  python-jinja
  python-poetry
  python-cleo
  python-poetry-core
  python-packaging
)
makedepends=(
  git
  python-build
  python-installer
  python-poetry-core
)
checkdepends=(
  python-pytest
)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('fb2b07885ea8b2f7d8462c7f45a11fb2aca8f7dd34622536b48d37c81f458aa5cb0ed8a1f21c666624318d5dabc134fd124983b98950d5c28badb17f782bb5a1')
b2sums=('2c493963d92c6afb47379294f0f83d415382af206b028da356a1be9b58db3d6838fbde8b104b9434c77800657a9659e8db138127ab49eef7819adedaa0f2678e')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

# poetry-related stuff is just icky
#check() {
#  cd "$pkgname"
#
#  # integration tests are sketchy
#  pytest -v tests/test_unit.py
#}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
