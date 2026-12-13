# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-purl
pkgver=1.6
pkgrel=9
pkgdesc="An immutable URL class for easy URL-building and manipulation"
arch=('any')
license=('MIT')
url="https://github.com/codeinthehole/purl"
depends=('python')
makedepends=('git' 'python-build' 'python-installer' 'python-wheel' 'python-setuptools')
checkdepends=('python-pytest')
source=("git+https://github.com/codeinthehole/purl.git#tag=$pkgver"
        "python-purl-1.6-drop-six.patch")
sha512sums=('8cd0576964727eaab4da3461456287d093b3702d1ce295b4abe1ad468391e6ccae273cf5ac7a66b4fcfa5332aae4adb594cb780d080052fdcf3013310b93fbc1'
            '1b65f7a01ac8fd8ffb48b04fc8558439c353cb853a3cb207d2fc621bdaed2b2e22e08c1d5ae02531066767788b33fb926e95c8cd01331967b2d0e1a508c3b77b')

prepare() {
  cd purl

  patch -Np1 -i ../python-purl-1.6-drop-six.patch
}

build() {
  cd purl
  python -m build --wheel --no-isolation
}

check() {
  cd purl
  python -m pytest
}

package() {
  cd purl
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
