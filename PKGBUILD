# Maintainer: Morten Linderud <foxboron@archlinux.org>
# Contributor: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: Antoine Pierlot-Garcin <antoine at bokbox dot com>

pkgname=python-pykka
pkgver=4.5.0
pkgrel=1
pkgdesc="Easy to use concurrency abstractions for Python using the actor model"
arch=('any')
url="http://pykka.readthedocs.org/"
license=('Apache-2.0')
depends=('python')
makedepends=('git' 'python-build' 'python-installer' 'python-hatchling')
source=("git+https://github.com/jodal/pykka.git#tag=v$pkgver")
sha512sums=('0330fcec376338a72c61fb00742d86d66e7a9bda4ce72186e16d2278e8f2d241a36a24fe3af89a92f1366f3d0d50676a2dbc8097a441231eb8b259c849656058')

build() {
  cd pykka
  python -m build --wheel --no-isolation
}

package() {
  cd pykka
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
