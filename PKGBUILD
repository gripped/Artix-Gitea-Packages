# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Guillaume Horel <guillaume.horel@gmail.com>

pkgname=python-psycopg-pool
# source is shared with python-psycopg package, hence the weird naming
_pkgname=python-psycopg
pkgver=3.3.4
pkgrel=1
pkgdesc='Connection pool for psycopg'
arch=(any)
url='https://www.psycopg.org/psycopg3/'
license=(LGPL-3.0-only)
depends=(python python-psycopg)
makedepends=(
  git
  python-build
  python-installer
  python-wheel
  python-setuptools
)
source=("$_pkgname::git+https://github.com/psycopg/psycopg.git#tag=pool-$pkgver")
sha512sums=('c7093b304d70947e3d2a690e3730fb9f4a22212eeaa7717d26dd022559055fa7b936880ce73e9c507c44c7d6b3ce75c9bf05f17dd9d46a192e898039b70b6453')
b2sums=('b11d9e72d9a72e04ee67ed35d078e53ce50687c8b4b04305a7f4bf70ad6a2280f3eac02a55234fe3e19561e842a889ff10b1d414e905565ba7ddabac84f35193')

build(){
  cd "$_pkgname/psycopg_pool"

  python -m build --wheel --no-isolation
}

package(){
  cd "$_pkgname/psycopg_pool"

  python -m installer --destdir="$pkgdir" dist/*.whl
}
