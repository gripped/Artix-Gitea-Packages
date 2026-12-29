# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-configupdater
pkgver=4.3
pkgrel=1
pkgdesc="Parser like ConfigParser but for updating configuration files"
url="https://github.com/pyscaffold/configupdater"
license=('MIT')
arch=('any')
depends=('python')
makedepends=('git' 'python-hatchling' 'python-hatch-vcs' 'python-build' 'python-installer')
checkdepends=('python-pytest')
source=("git+https://github.com/pyscaffold/configupdater.git#tag=v$pkgver")
sha512sums=('5de39f8509be49009f5bef3b721836593a7d9a1ff20593226ca5ed064023a1e53660bd94e447ca562a4f468a2fc97c0d4a0ead37e8045088bf47afc0c60ab7b6')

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
