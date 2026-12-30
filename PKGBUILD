# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-meteorjson
pkgver=3.13.0
pkgrel=1
pkgdesc="Fast Python JSON library forked from orjson"
arch=('x86_64')
url="https://github.com/trailofbits/meteorjson"
license=('MPL-2.0' 'Apache-2.0 OR MIT')
depends=(
  'glibc'
  'libgcc'
  'python'
)
makedepends=(
  'git'
  'maturin'
  'python-installer'
  'rust'
)
checkdepends=(
  'gunicorn'
  'python-dateutil'
  'python-faker'
  'python-flask'
  'python-httpx'
  'python-numpy'
  'python-pandas'
  'python-pendulum'
  'python-psutil'
  'python-pytest'
  'python-pytz'
)
source=("git+https://github.com/trailofbits/meteorjson.git#tag=v$pkgver")
sha512sums=('02f3ef6aba40bb8a055a1144ab6092f169d08b000d4553307bb3ccb61793ec43c79c77ebf383a323ceed17647c1156dede5ad0a994870f1c953465ff35f2a7bc')

prepare() {
  cd meteorjson
  # all targets: maturin runs `cargo metadata`, which needs every crate in Cargo.lock
  cargo fetch --locked
}

build() {
  cd meteorjson
  # Rust needs native object code from the bundled yyjson C library.
  CFLAGS+=" -ffat-lto-objects" maturin build --release --frozen
}

check() {
  cd meteorjson
  python -m venv --system-site-packages --without-pip test-env
  test-env/bin/python -m installer target/wheels/*.whl
  test-env/bin/python -m pytest

  PATH="$PWD/test-env/bin:$PATH" ./integration/run thread init
  # Run Gunicorn under the venv and avoid upstream's process-wide pkill.
  (
    export PYTHONMALLOC=debug
    test-env/bin/python -m gunicorn --chdir integration --preload --bind 127.0.0.1:8001 --workers 2 wsgi:app &
    local server=$!
    trap 'kill "$server"' EXIT
    sleep 2
    test-env/bin/python integration/client 8001
  )
}

package() {
  cd meteorjson
  python -m installer --destdir="$pkgdir" target/wheels/*.whl
  install -Dm644 LICENSE-* -t "$pkgdir/usr/share/licenses/$pkgname/"
}
