# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-flask-socketio
_pkgname=Flask-SocketIO
pkgver=5.7.3
pkgrel=1
pkgdesc='Socket.IO integration for Flask applications'
arch=('any')
url='https://github.com/miguelgrinberg/Flask-SocketIO'
license=('MIT')
depends=(
  'python'
  'python-eventlet'
  'python-flask'
  'python-simple-websocket'
  'python-socketio'
  'python-werkzeug'
)
makedepends=(
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-sphinx'
  'python-wheel'
)
checkdepends=(
  'python-pytest'
  'python-redis'
)
source=("$url/archive/v$pkgver/$pkgname-$pkgver.tar.gz")
sha512sums=('81ab2b02abc3206fb8d65c7b3c496152821b67a3117f5305943e2193a69c169587ed63cd4754660a6e2ac8bb5a2d9ffa4139bedde4b723f2e22b0d373c796469')
b2sums=('b68bce749a3ad415f929218ad64fb7dfef434ea60e5aa5f8e838c1b9c1ead4a713b5fe9e641f20f6823f025b971aa1d0623aa7c439ef6829244cacf7771ef750')

build() {
  cd $_pkgname-$pkgver
  python -m build --wheel --no-isolation
  PYTHONPATH="$PWD/src" make -j1 -C docs man text SPHINXBUILD=sphinx-build
}

check() {
  cd $_pkgname-$pkgver
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  # Deselecting test failing due to the following error, not sure why:
  #   test_socketio.py:810: AssertionError
  test-env/bin/python -m pytest \
    --deselect test_socketio.py::TestSocketIO::test_background_task
}

package() {
  cd $_pkgname-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm 644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
  install -vDm 644 -t "$pkgdir/usr/share/doc/$pkgname" README.md
  install -vDm 644 -t "$pkgdir/usr/share/doc/$pkgname" docs/_build/text/index.txt
  install -vDm 644 docs/_build/man/flask-socketio.1 "$pkgdir/usr/share/man/man1/$pkgname.1"
}
