# Maintainer: Carl Smedstad <carsme@archlinux.org>

pkgname=python-electrum-aionostr
pkgver=0.2.0
pkgrel=1
pkgdesc="Asyncio nostr client for Python"
arch=('any')
url="https://github.com/spesmilo/electrum-aionostr"
license=('BSD-3-Clause')
depends=(
  'python'
  'python-aiohttp'
  'python-aiohttp-socks'
  'python-electrum-ecc'
)
makedepends=(
  'git'
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-wheel'
)
checkdepends=(
  'python-click'
  'python-cryptography'
  'python-pytest'
)
optdepends=(
  'python-click: for command line interface'
  'python-cryptography: for NIP-04 encryption'
  'python-orjson: for faster JSON parsing'
)
source=("git+$url.git#tag=$pkgver?signed")
sha512sums=('4ef71303a4a06f2705e781e9d3c95bcca191996568c05bc68c458a26904e9ea72c1429a0ddece62f65a2962ef2997193216fcb6cf8b12c9976ca0de84e491f94')
validpgpkeys=('4AD64339DFA05E20B3F6AD51E7B748CDAF5E5ED9') # SomberNight <somber.night@protonmail.com>

build() {
  cd ${pkgname#python-}
  python -m build --wheel --no-isolation
}

check() {
  cd ${pkgname#python-}
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest
}

package() {
  cd ${pkgname#python-}
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
