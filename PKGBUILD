# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-filelock
pkgver=4.5.1
pkgrel=1
pkgdesc="A platform-independent file lock"
arch=('any')
url="https://github.com/tox-dev/filelock"
license=('MIT')
depends=('python')
makedepends=(
  'git'
  'python-build'
  'python-hatch-fancy-pypi-readme'
  'python-hatch-vcs'
  'python-hatchling'
  'python-installer'
  'python-python-sbom'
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
b2sums=('1e63e630d31571950447b07c56586b3c4a6e0dab42c49ca0e86ed3bc02402a979524ad5a93291467777a33ffe6cd17b2e15b3f0ab01e2fe60c413b9bcc2e10bd')

prepare() {
  cd ${pkgname#python-}

  # Skip the Windows-only cleanup test on non-Windows platforms.
  sed -i '/^def test_soft_windows_unlink_gives_up_after_every_attempt_is_denied(/i @pytest.mark.skipif(sys.platform != "win32", reason="windows-only")' \
    tests/soft/exclusive/test_publication_cleanup.py

  # Chroot procfs can withhold boot_id, making this start-token case fall back to a /proc scan.
  # https://github.com/tox-dev/filelock/pull/1063
  sed -i 's/pytest.param(1 << 64, 0, id="another-boot")/pytest.param(1 << 64, int(not filelock._identity._process._BOOT_ID), id="another-boot")/' \
    tests/identity/test_process.py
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
