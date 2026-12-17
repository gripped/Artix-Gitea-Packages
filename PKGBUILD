# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-python-discovery
pkgver=1.9.14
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
sha512sums=('4c985aee05169944650051a035ca18f6998947cda8a1a59fac464ac5ca797b64a44bcf709853f636b880710251569f9ec2e9b8f7fb94a65a2f39b657cdbc687b'
            '068c7ae0cd754733fbfa2dc79c418bd53e8260e029e59d399ad5751466efa091aee81c74bb6802fc39574f49c65002bd9dca8b30f825e23fb47479043d386152')
b2sums=('e7d1dbd24e5db048a5b0a0b8658a0160b644c7816a463b9002bbdccb5eb969346575919659e1a90c32ae5b0ac15835fe26a2013f2406e67411feb51ea3d4e98e'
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
