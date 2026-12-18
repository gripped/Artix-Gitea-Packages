# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-python-sbom
pkgver=0.7.0
pkgrel=1
pkgdesc='SBOMs for Python distributions: write PEP 770 CycloneDX SBOMs into wheels'
arch=(any)
url='https://python-sbom.readthedocs.io/'
license=(MIT)
depends=(
  python
  python-installer
  python-packaging
  python-packageurl-python
  python-zipremove
)
makedepends=(
  git
  python-build
  python-hatchling
  python-hatch-vcs
  python-hatch-fancy-pypi-readme
)
optdepends=(
  'python-hatchling: python-sbom[hatch] backend'
  'python-pdm-backend: python-sbom[pdm-backend] backend'
  'python-setuptools: python-sbom[setuptools] backend'
  'python-jsonschema-rs: sbom validation'
  'python-license-expression: sbom validation'
  'python-spdx-tools: sbom validation'
)
source=("$pkgname::git+https://github.com/tox-dev/python-sbom#tag=$pkgver")
sha512sums=('80d80846cd9fa4d8d51e6bf2bfbc08a452700e258db62cb99960d551134b28146379aca273b76e7361eccaf44cd970999286e602e6f9efaae5e1cb34eb436000')
b2sums=('591071a750fda8a917fc7367bfa841be1c0d80581ddd56eb26966ecf73dbc4d55f2e8cd197b0630bbbeb3713008e7ae7c31f562bd6200e7743d3cd7c82082a07')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
