# Maintainer: Jelle van der Waa <jelle@archlinux.org>

pkgname=python-asgiref
pkgver=3.13.0
pkgrel=1
pkgdesc="Reference ASGI adapters and channel layers"
arch=(any)
url="https://github.com/django/asgiref"
license=('BSD-3-Clause')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel')
checkdepends=(python-packaging python-pytest python-pytest-asyncio)
depends=('python')
source=("git+https://github.com/django/asgiref.git#tag=$pkgver")
sha256sums=('1c89b12eb4f530461e565372379b6816869f216340c6195b26edaa8d39ebab2e')

build() {
    cd asgiref
    python -m build --wheel --no-isolation
}

check() {
    cd asgiref
    PYTHONPATH=. pytest .
}

package() {
    cd asgiref
    python -m installer --destdir="$pkgdir" dist/*.whl

    install -Dm 644 LICENSE "$pkgdir"/usr/share/licenses/$pkgname/LICENSE
}
