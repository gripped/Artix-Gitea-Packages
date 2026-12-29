# Maintainer: Carl Smedstad <carsme@archlinux.org>
# Contributor: Filipe Nascimento <flipee at tuta dot io>
# Contributor: Julien Nicoulaud <julien DOT nicoulaud AT gmail DOT com>

pkgname=python-cachelib
pkgver=0.17.1
pkgrel=1
pkgdesc="A collection of cache libraries in the same API interface. Extracted from werkzeug"
arch=(any)
url="https://github.com/pallets/cachelib"
license=(BSD-3-Clause)
depends=(python)
makedepends=(
  python-build
  python-flit-core
  python-installer
  python-wheel
)
checkdepends=(
  memcached
  python-boto3
  python-pylibmc
  python-pymongo
  python-pytest-xprocess
  python-redis
  valkey
)
optdepends=(
  'python-boto3: for S3 backend'
  'python-pylibmc: for memcached backend'
  'python-pymongo: for MongoDB backend'
  'python-redis: for Redis backend'
)
source=("$url/archive/$pkgver/$pkgname-$pkgver.tar.gz")
b2sums=('54318aa56923b46a256fe98a0a3dd12c1e0b8426f8050551d5e268f43684011e66d9bd89ea776c0011ade5076cad7d6e59971d8ce709b9854e01006268d81d7f')

build() {
  cd ${pkgname#python-}-$pkgver
  python -m build --wheel --no-isolation --skip-dependency-check
}

check() {
  cd ${pkgname#python-}-$pkgver
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  # The Python valkey and Google Cloud Storage clients are not packaged in the
  # repositories; the GCS tests also require a fake-gcs-server emulator.
  test-env/bin/python -m pytest \
    --deselect tests/test_dynamodb_cache.py \
    --deselect tests/test_googlecloudstorage_cache.py \
    --deselect tests/test_mongodb_cache.py \
    --deselect tests/test_valkey_cache.py
}

package() {
  cd ${pkgname#python-}-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE.txt
}
