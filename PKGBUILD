# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-python-sbom
pkgver=0.6.0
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
sha512sums=('1c478d08da3c4e899966f24f386b371ff249d2772daffa4b89692141314346f69391b73a11e8aef53470a00ff75f60b3ecf1f4eb5ec23050d17a90fbe5fa65ce')
b2sums=('4b1c52be0580fa3f7db1d0ed3c10710ed0bd99cde968a579705afad36777a7309569be46c0b9c63f781cd2471d79a1f5f1266c48b41ce8f8e4a61a2c663d3dc9')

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
