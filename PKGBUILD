# Maintainer: Jelle van der Waa <jelle@archlinux.org>
# Contributor: Anthony25 <Anthony Ruhier>
# Contributor Jeremy "Ichimonji10" Audet <ichimonji10 at gmail dot com>

_name=django-debug-toolbar
pkgname=python-django-debug-toolbar
pkgver=7.0.0
pkgrel=1
pkgdesc='A configurable set of panels that display various debug information about the current request/response.'
arch=(any)
url='https://github.com/django-commons/django-debug-toolbar'
license=(BSD-3-Clause)
makedepends=(git python-build python-installer python-wheel python-hatchling)
checkdepends=(python-jinja python-html5lib)
depends=(python-django python-sqlparse)
source=("git+${url}.git#tag=$pkgver")
sha256sums=('582c183fed2c8296a4d161dc5f7131b95f113677933835fdc880efa6bee40f90')

build() {
  cd "$_name"
  python -m build --wheel --no-isolation
}

check() {
  cd "$_name"
  # The upstream test settings require the unpackaged django-template-partials.
  #PYTHONPATH=. DB_BACKEND=sqlite3 DB_NAME=":memory:" DJANGO_SETTINGS_MODULE=tests.settings python -m django test tests
}

package() {
  cd "$_name"
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm 644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

# vim:set ts=2 sw=2 et:
