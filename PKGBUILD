# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-wand
pkgver=0.7.4
pkgrel=1
pkgdesc="Ctypes-based simple MagickWand API binding for Python"
url="https://github.com/emcconville/wand"
license=('MIT')
arch=('any')
depends=('imagemagick' 'python')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel')
checkdepends=('libjpeg-turbo' 'python-pytest')
source=("git+https://github.com/emcconville/wand.git#tag=$pkgver")
sha512sums=('aa2f713555ca1ef011dfc3c91b835f69f5469f5c30b2289597643cdcaa8c1b5161cb4962f77cbe1a8abef6514dda5d0dfc0f8cfbbdc121cd73ebdf6bd4846c85')

build() {
  cd wand
  PYTHONPATH="$PWD" python -m build --wheel --no-isolation
}

check() {
  cd wand
  pytest
}

package() {
  cd wand
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
