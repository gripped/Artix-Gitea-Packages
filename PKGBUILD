# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Guillaume Horel <guillaume.horel@gmail.com>

pkgname=python-psycopg
pkgver=3.3.11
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
sha512sums=('876f7ccd3170ec9744b57487eb5858102274aab1592e8be984f46a969e9d89407ed3f93896ed5675ea6d511f6f2c8455bfc7f98cd3bbc99382ec137141488f1b'
            '1cd8f204e5fbc4227b87deb1b44a3717ad0a835212a02f95b0a21d2b6d7ca341167f32e5b7cc24a3a11c907261d86acfdf606fad3636d7c872b611fbd47f5e16')
b2sums=('2d3e962e94d95b5f5dba67685983af59a0d51f3d885904b8bbceae5dbe03fa15793a2021fdc30a6f429c946d7115896de6fcc0763a3b0bd8576e0c94d0d9851d'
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
