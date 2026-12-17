# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Tobias Roettger <toroettg@gmail.com>

pkgname=python-platformdirs
pkgver=4.15.1
pkgrel=1
pkgdesc='A library to determine platform-specific system directories'
arch=(any)
url='https://github.com/tox-dev/platformdirs'
license=(MIT)
depends=(python)
makedepends=(
  git
  python-build
  python-installer
  python-hatchling
  python-hatch-vcs
  python-hatch-fancy-pypi-readme
  python-python-sbom
  python-python-sbom-backend
)
checkdepends=(
  python-pytest
  python-pytest-mock
  python-appdirs
  python-coverage
)
source=("$pkgname::git+$url#tag=$pkgver")
sha512sums=('3feaffaf1c16b945e69bbac685b544a3496846610637528a497c23725766da17ca4119e3424872bf510f5ed14e4e02aa9d2fc036845e2d721fb6bc8627b63c9c')
b2sums=('8442eb96157a6c2c55970953f7bb63ec30f7a17d3aa99ec5309eee51bb8ece94d663330610266076870a881b66133eb746693367903b1b301a305aa12064b358')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  # temporary install
  python -m installer --destdir="$(pwd)/tmp" dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PYTHONPATH="$(pwd)/tmp/$site_packages"

  local pytest_options=(
    -vv
    --deselect tests/checkers.py
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
