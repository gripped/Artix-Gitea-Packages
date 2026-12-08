# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-configupdater
pkgver=4.2
pkgrel=1
pkgdesc="Parser like ConfigParser but for updating configuration files"
url="https://github.com/pyscaffold/configupdater"
license=('MIT')
arch=('any')
depends=('python')
makedepends=('git' 'python-hatchling' 'python-hatch-vcs' 'python-build' 'python-installer')
checkdepends=('python-pytest')
source=("git+https://github.com/pyscaffold/configupdater.git#tag=v$pkgver")
sha512sums=('74f3d26fd2f6c956411ef9473928c71304096a1f703ac3abc9db975465b8e686ca2cace84e90328e36f4bb92c27a613e2b6efd01b4c42bd926ccd7872160d77c')

build() {
  cd configupdater
  python -m build --wheel --no-isolation
}

check() {
  cd configupdater
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest
}

package() {
  cd configupdater
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -Dm644 LICENSE.txt -t "$pkgdir"/usr/share/licenses/$pkgname/
}
