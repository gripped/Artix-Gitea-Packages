# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-funcparserlib
pkgver=1.0.1
pkgrel=6
pkgdesc="Recursive descent parsing library based on functional combinators"
url="https://funcparserlib.pirx.ru"
license=('MIT')
arch=('any')
depends=('python')
makedepends=('python-build' 'python-installer' 'python-poetry-core')
source=("$pkgname-$pkgver.tar.gz::https://github.com/vlasovskikh/funcparserlib/archive/$pkgver.tar.gz"
        "python-funcparserlib-1.0.1-drop-six.patch")
sha512sums=('d64fe07337822077a0aab6d5049cd81f2ac56ccd9d1db2522c245cadf8cc8421ff1c7931f6a075d821a8634ac8aea51c7ae30fe763e679b70b35955a3f6aa8c7'
            '18ece715d6c3075ecdd167910c995ff7f12f56bd4605afe3a90ce2de5c1d2dbf5032efb3fe9bf8eff868df57de75d2f0a1e7474416e949883277239c69fe5ec2')

prepare() {
  cd funcparserlib-$pkgver
  patch -Np1 -i ../python-funcparserlib-1.0.1-drop-six.patch
}

build() {
  cd funcparserlib-$pkgver
  python -m build -nw
}

check() {
  cd funcparserlib-$pkgver
  python -m unittest discover
}

package() {
  cd funcparserlib-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
