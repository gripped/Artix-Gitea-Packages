# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>

pkgname=python-pam
pkgver=2.1.2
pkgrel=1
pkgdesc='Pure Python interface to the Pluggable Authentication Modules system'
arch=(any)
url='https://github.com/FirefighterBlu3/python-pam'
license=(MIT)
depends=(python pam)
makedepends=(
  git
  python-build
  python-installer
  python-poetry-core
)
checkdepends=(python-pytest)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('fa20d6f9942180355be032623d8ecaf6ec12ada389537eadb9ea755e3f829c0ad19c9117e9a1fb52c4ab7cbd9c541cec605bfac02d21ec6c2e9c7f90ff9777e4')
b2sums=('77bc2cb74690b972bd1ab0770735dbc8102d6bd400475a993c4fcf8efd2f4599952062fa94a956ecaaa56d612d36b5e4fa6dfd5f5fac4c9619f958e1b88e3f5e')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")

  # install to temporary directory
  python -m installer --destdir="$PWD/tmp_install" dist/*.whl

  PYTHONPATH="$PWD/tmp_install$site_packages" pytest -v
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
