# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Guillaume Horel <guillaume.horel@gmail.com>

pkgname=python-psycopg
pkgver=3.3.10
pkgrel=1
pkgdesc='PostgreSQL database adapter for Python'
arch=(x86_64)
url='https://www.psycopg.org/psycopg3/'
license=(LGPL-3.0-only)
depends=(
  glibc
  python
  postgresql-libs
)
makedepends=(
  git
  cython
  python-build
  python-installer
  python-wheel
  python-setuptools
)
checkdepends=(python-pytest python-pytest-asyncio)
source=(
  "$pkgname::git+https://github.com/psycopg/psycopg.git#tag=$pkgver"
  remove-version-constraint.patch
)
sha512sums=('fea9fba16e32b6ced52ba69c611587b13d21d773e15fde489496dc64186b559f86d827fc2a736e125afbfc1a1368191456d53b1904c85ae3e00902754c0760e5'
            '1cd8f204e5fbc4227b87deb1b44a3717ad0a835212a02f95b0a21d2b6d7ca341167f32e5b7cc24a3a11c907261d86acfdf606fad3636d7c872b611fbd47f5e16')
b2sums=('84cb481cc8dca1a5ff857e618ed0cd171ee2927c7a14887bf4bc201b39f402699a25b5d6ef2cb87adeb3d16c32e645bef3a6aeff962dbcee30654cc9e63da7b9'
        'e4c59715565f4388c3087726762c409d60d2e11eea4065fad20b9e6580d1f5455821f86eb83e60029e2231e68c9662a2726df0de956edc069f82199d2a64c1f9')

prepare() {
  cd "$pkgname"

  patch -p1 -i "$srcdir/remove-version-constraint.patch"
}

build(){
  cd "$pkgname"

  for pkg in psycopg psycopg_c; do
    pushd "$pkg"
    python -m build --wheel --no-isolation
    popd
  done
}

package(){
  cd "$pkgname"

  for pkg in psycopg psycopg_c; do
    pushd "$pkg"
    python -m installer --destdir="$pkgdir" dist/*.whl
    popd
  done
}
