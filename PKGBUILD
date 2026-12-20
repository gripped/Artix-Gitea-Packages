# Maintainer: Filipe Laíns (FFY00) <lains@archlinux.org>
# Maintainer: Robin Candau <antiz@archlinux.org>

_pkgname=python-multipart
pkgname=python-$_pkgname
pkgver=0.0.37
pkgrel=2
pkgdesc='streaming multipart parser for Python'
arch=('any')
url='https://multipart.fastapiexpert.com'
license=('Apache-2.0')
depends=('python')
makedepends=('git' 'python-build' 'python-installer' 'python-hatchling' 'python-uv-dynamic-versioning')
checkdepends=('python-pytest' 'python-yaml')
source=("git+https://github.com/kludex/python-multipart.git#tag=${pkgver}")
sha512sums=('e6a164a8dad39f1c3a52cd291901ec96e7f71256f26839861a000fb74d9c67bd7a6021c4a1ab2a7706c29671cf08b6c963b07383b115a8f6470f76da30f2ae39')

build() {
  cd $_pkgname

  python -m build --wheel --no-isolation
}

check() {
  cd $_pkgname

  pytest -v
}

package() {
  cd $_pkgname

  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm 644 LICENSE.txt "$pkgdir"/usr/share/licenses/$pkgname/LICENSE
}

# vim:set ts=2 sw=2 et:
