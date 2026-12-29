# Maintainer: David Runge <dvzrv@archlinux.org>

pkgname=python-hishel
_name="${pkgname#python-}"
pkgver=2.1.0
pkgrel=1
pkgdesc="An elegant HTTP Cache implementation for HTTPX and HTTP Core"
arch=(any)
url="https://github.com/karpetrosyan/hishel"
license=(BSD-3-Clause)
depends=(
  python
  python-msgpack
  python-typing_extensions
)
makedepends=(
  python-build
  python-hatchling
  python-hatch-fancy-pypi-readme
  python-installer
)
checkdepends=(
  python-anyio
  python-anysqlite
  python-fakeredis
  python-fastapi
  python-httpx
  python-httpx2
  python-inline-snapshot
  python-pytest
  python-redis
  python-requests
  python-time-machine
  python-trio
)
optdepends=(
  'python-anyio: for general async as well as httpx and httpx2 support'
  'python-anysqlite: for general async as well as httpx and httpx2 support'
  'python-boto3: for S3 support'
  'python-fastapi: for FastAPI support'
  'python-httpx: for HTTP support with httpx'
  'python-httpx2: for HTTP support with httpx2'
  'python-redis: for Redis support'
  'python-requests: for requests support'
)
source=($_name-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz)
sha512sums=('135def1954e13b062872bec01250c0c0fc5a16c156cf81684e6c2b4f226c8d001d81a98a05a53ae4547c1b29f9162e135beefe68888f8d5ae5d34e227e02cf38')
b2sums=('a3bb58a8650f0bacd423b3a6a3e60e5a24d0dc8a3f4901c4dc52150665af8daaa6ec2c2faf03c99058b83ecd7e67b658f484431292f5a8b78b1e8c472aa2cbef')

build() {
  cd $_name-$pkgver
  python -m build --wheel --no-isolation
}

check() {
  local pytest_options=(
    -vvv
  )

  cd $_name-$pkgver
  PYTHONPATH=src pytest "${pytest_options[@]}"
}

package() {
  cd $_name-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname/"
  install -vDm 644 README.md -t "$pkgdir/usr/share/doc/$pkgname/"
}
