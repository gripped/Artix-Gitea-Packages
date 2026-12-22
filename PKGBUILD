# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Hugo Osvaldo Barrera <hugo@barrera.io>
# Contributor: Daniel M. Capella <polycitizen@gmail.com>
# Contributor: Hugo Osvaldo Barrera <hugo@barrera.io>
# Contributor: Limao Luo <luolimao+AUR@gmail.com>
# Contributor: Jeremy Sands <cto@jeremysands.com>

pkgname=python-parsedatetime
pkgver=2.6.1
pkgrel=1
pkgdesc="Parse human-readable date/time strings."
arch=('any')
license=('Apache-2.0')
url='https://github.com/bear/parsedatetime'
depends=('python')
makedepends=('git' 'python-setuptools' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-pytest')
source=("git+https://github.com/bear/parsedatetime.git#tag=v$pkgver")
sha512sums=('ca9621aabd3a77159224e9e111daafd2d502303fe037d015733d9fdfa4e230fe3730d877e1da9a1da31df16b9e65e7b93ff80cd49a21abb6396b6066f0f736c9')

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
