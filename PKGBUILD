# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-python-sbom
pkgver=0.7.1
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
sha512sums=('a4e1935cb85f3a06556063a97e6e573649db0e988567bdb3d6aac041219c5c9f456333418238d3624ff9c89b19fdc5f60a08cb06804d9beb47b9266ea3e7918c')
b2sums=('39bf68fda106f7c0b86d68d1de29f04359994bfe2eb8042c31c18fad7e1d49ffeb82c79d1748daeb40f3d93d4adcf9ace4886d86582574ddb7acc3a718f59a94')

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
