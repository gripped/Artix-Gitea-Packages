# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Hugo Osvaldo Barrera <hugo@barrera.io>
# Contributor: Daniel M. Capella <polycitizen@gmail.com>
# Contributor: Hugo Osvaldo Barrera <hugo@barrera.io>
# Contributor: Limao Luo <luolimao+AUR@gmail.com>
# Contributor: Jeremy Sands <cto@jeremysands.com>

pkgname=python-parsedatetime
pkgver=2.8
pkgrel=1
pkgdesc="Parse human-readable date/time strings."
arch=('any')
license=('Apache-2.0')
url='https://github.com/bear/parsedatetime'
depends=('python')
optdepends=('python-pyicu: ICU locale support')
makedepends=('git' 'python-setuptools' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-pytest')
source=("git+https://github.com/bear/parsedatetime.git#tag=v$pkgver")
sha512sums=('0c6cac293ac0bdb0376ade7e2966b64c79e70bc0c91c6b9d3708d2cb0e30790cd4e0c600d4d3506d80bb10a1690bda90d5d092f205585d6ac28e144ab0018779')

build() {
  cd parsedatetime
  python -m build --wheel --no-isolation
}

check() {
  cd parsedatetime
  pytest
}

package() {
  cd parsedatetime
  python -m installer --destdir="$pkgdir" dist/*.whl
}
