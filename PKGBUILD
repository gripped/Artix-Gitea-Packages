# Maintainer: Johannes Löthberg <johannes@kyriasis.com>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-pylibmc
_pkgname=${pkgname#python-}
pkgver=1.7.0
pkgrel=1
pkgdesc='Quick and small memcached client for Python'
arch=('x86_64')
url='https://github.com/lericson/pylibmc'
license=('BSD-3-Clause')
depends=(
  'glibc'
  'libmemcached'
  'python'
  'zlib'
)
makedepends=(
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-wheel'
)
checkdepends=(
  'memcached'
  'python-pytest'
)
source=("$pkgname-$pkgver.tar.gz::$url/archive/$pkgver.tar.gz")
sha256sums=('9c9a170fa1466e162a09f0fe47c085b58fe5964ca5c059276b318694bbfc974b')

build() {
  cd "$_pkgname-$pkgver"
  python -m build --wheel --no-isolation
}

check() {
  cd "$_pkgname-$pkgver"
  # shellcheck disable=SC2317
  _teardown() {
    if [ -f "$PWD/memcached.pid" ]; then
      kill "$(cat "$PWD/memcached.pid")"
    fi
  }
  trap '_teardown' EXIT
  memcached --port=11211 --pidfile="$PWD/memcached.pid" --daemon

  python -m installer --destdir="tmp_install" dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  PYTHONPATH="$PWD/tmp_install/$site_packages" pytest \
    --doctest-modules --doctest-glob='*.txt' tests
}

package() {
  cd "$_pkgname-$pkgver"
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
