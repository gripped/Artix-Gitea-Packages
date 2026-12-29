# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-python-discovery
pkgver=1.9.16
pkgrel=1
pkgdesc='Python interpreter discovery'
arch=(any)
url='https://python-discovery.readthedocs.io'
license=(MIT)
depends=(
  python
  python-filelock
)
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
  python-setuptools
)
source=(
  "$pkgname::git+https://github.com/tox-dev/python-discovery#tag=$pkgver"
  no-vermin.patch
)
sha512sums=('b40b881722fd37517a5ae26fd07eed8f6af4cc325c7ede8e43267582fad56e7acb2c367a092498fb902608f5ddbadd427d9f73d8423e2af1ed86cc3cba90d889'
            '068c7ae0cd754733fbfa2dc79c418bd53e8260e029e59d399ad5751466efa091aee81c74bb6802fc39574f49c65002bd9dca8b30f825e23fb47479043d386152')
b2sums=('54f781329ea8fabbb41055aa1c064852c78760c0796e10244bcd69c1da79cd2f9d4e73d976ff7d245164ab7fe487a6e5332af0542fc992443a95dfc5612710f0'
        '629feb031a435c2e80047ba3c42cdec099f2b446810d4bab99867a0b017828730b78bdc4341eb70407cbbf30aaa7d1cabb6dbbbb399b9488827c7b1904ae2573')

prepare() {
  cd "$pkgname"

  # we don't want to detect old python versions
  patch -p1 -i "$srcdir/no-vermin.patch"
}

build() {
  cd "$pkgname"

  SETUPTOOLS_SCM_PRETEND_VERSION="$pkgver" python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  # temporary install
  python -m installer --destdir="$(pwd)/tmp" dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PYTHONPATH="$(pwd)/tmp/$site_packages"

  pytest -v
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
