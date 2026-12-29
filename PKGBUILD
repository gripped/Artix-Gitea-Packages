# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-webcolors
pkgver=26.12.1
pkgrel=1
pkgdesc="A library for working with the color formats defined by HTML and CSS"
url="https://github.com/ubernostrum/webcolors"
license=('BSD-3-Clause')
arch=('any')
depends=('python')
makedepends=('git' 'python-build' 'python-installer' 'python-pdm-backend')
checkdepends=('python-pytest')
source=("git+https://github.com/ubernostrum/webcolors.git#tag=$pkgver")
sha512sums=('563e3f60b835fe9810c704cfa33cc2be734f83a5bec0ebfb0ce4cd6dc77d6d0fe245ab09cf555933c5aad2822ae8e589569a3895153d6f447c24ba88b65ee549')

build() {
  cd webcolors
  python -m build -nw
}

check() {
  cd webcolors
  PYTHONPATH="$PWD"/src pytest
}

package() {
  cd webcolors
  python -m installer -d "$pkgdir" dist/*.whl
}
