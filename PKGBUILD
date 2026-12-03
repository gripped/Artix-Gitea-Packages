# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-filelock
pkgver=4.1.2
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
b2sums=('6d81a2e73203cfcb169481d1ae18ef1fdaa11482480e791000e1ed782f98d4615057b1ec9e4db00b42e5d460a7d9dbf44a017ce1b044df1249c9e77313dfd442')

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
