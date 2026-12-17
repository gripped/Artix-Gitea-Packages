# Maintainer: Filipe Laíns (FFY00) <lains@archlinux.org>

_pkgname=pipx
pkgname=python-$_pkgname
pkgver=1.21.7
pkgrel=1
pkgdesc='Install and Run Python Applications in Isolated Environments'
arch=('any')
url='https://github.com/pypa/pipx'
license=('MIT')
depends=('python' 'python-userpath' 'python-argcomplete' 'python-packaging' 'python-platformdirs' 'python-filelock')
makedepends=('git' 'python-build' 'python-installer' 'python-hatchling' 'python-hatch-vcs' 'python-docutils' 'python-hatch-fancy-pypi-readme')
#checkdepends=('python-tox' 'python-pytest')
source=(git+https://github.com/pypa/pipx.git#tag=${pkgver})
sha512sums=('54357fe08bf1fac17d9bc43f552bff4948859a63246683f23fa32f34a0a25a59b9e8c23975f6ff8ed773c1493cfd91d98b0b066e3bb0c319519024c3e8ef0846')

prepare() {
  cd $_pkgname

  # Build with Hatchling directly to skip the unpackaged SBOM backend.
  sed -i -e 's/^build-backend = "python_sbom_backend:hatchling"$/build-backend = "hatchling.build"/' \
         -e '/^\[build-system\]/,/^\[project\]/{ /^  "python-sbom-backend>=0\.1",$/d; }' pyproject.toml
}

build() {
  cd $_pkgname

  SETUPTOOLS_SCM_PRETEND_VERSION=${pkgver} \
  python -m build -nw
}

#check() {
#  cd $_pkgname
#
#  nox
#}

package() {
  cd $_pkgname

  python -m installer -d "$pkgdir" dist/*.whl

  install -Dm 644 LICENSE "$pkgdir"/usr/share/licenses/$pkgname/LICENSE
}

# vim:set ts=2 sw=2 et:
