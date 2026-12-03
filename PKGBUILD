# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-filelock
pkgver=4.2.0
pkgrel=1
pkgdesc="A platform-independent file lock"
arch=('any')
url="https://github.com/tox-dev/filelock"
license=('MIT')
depends=('python')
makedepends=(
  'git'
  'python-build'
  'python-hatch-vcs'
  'python-hatchling'
  'python-installer'
)
checkdepends=(
  'python-coverage'
  'python-pytest'
  'python-pytest-asyncio'
  'python-pytest-mock'
  'python-pytest-randomly'
  'python-pytest-timeout'
  'python-virtualenv'
)
source=("git+$url.git#tag=$pkgver")
b2sums=('5d4b7267f0fd581081a71835a83e2412b4aaaa8e43ea399271456c6d50a283cc6523626276267801fa84c3d4657031ff5898e4ca04bbb272d5df24780a5df456')

prepare() {
  cd ${pkgname#python-}

  # Scope fstat mocks to lock descriptors so pytest can read its capture files.
  # https://github.com/tox-dev/filelock/pull/893
  git show --format= 65f5ea039c30ac6a77f09a88c1920503bff10a82 -- \
    tests/test_fork_backends.py tests/test_soft_stale.py | git apply
}

build() {
  cd ${pkgname#python-}
  python -m build --wheel --no-isolation
}

check() {
  cd ${pkgname#python-}
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest -W ignore::DeprecationWarning
}

package() {
  cd ${pkgname#python-}
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
