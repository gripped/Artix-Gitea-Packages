# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>

pkgname=python-pam
pkgver=2.1.3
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
sha512sums=('f6ba6f1517e9e98da3a359dc6da66bfe7349b01fdf0a07e1e6b812ce21a7d7449d722a20a045252f67ad1ecbb0e71a2f0b46952e27a945a8acd6e5e249bf2835')
b2sums=('b0c39800af4af12fd914b1998ccf67d2cfc648c76bac5c871067cf47b81400d150993686f17df4c62d584c155246e83c9fcc013c11804857d71132daeaacdaa9')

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
