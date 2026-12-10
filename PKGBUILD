# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-python-discovery
pkgver=1.9.11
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
sha512sums=('f2c4fc0cc22cdb16305a9001723e6506414134274276834a6858905cf8d16a9c72aaaf6965b9913491eed2a75d35256f9b8c439ae6ae721636c3be8e6a214983'
            '068c7ae0cd754733fbfa2dc79c418bd53e8260e029e59d399ad5751466efa091aee81c74bb6802fc39574f49c65002bd9dca8b30f825e23fb47479043d386152')
b2sums=('ba233ee768fca0fa29ba0b6ca00056aed30f5d9a75f7d4df5f0d796d4f431829b7e8903e94956002f1df7a3f5923cc5829c64e530230142d4af88050c9451809'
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
