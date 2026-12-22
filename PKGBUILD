# Maintainer: Jelle van der Waa <jelle@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>

_pkgname=html5-parser
pkgname=python-html5-parser
pkgver=0.5.1
pkgrel=1
pkgdesc="Fast C based HTML 5 parsing for python"
arch=('x86_64')
url="https://github.com/kovidgoyal/${_pkgname}"
license=('Apache-2.0')
depends=('python-chardet' 'python-lxml')
makedepends=('python-setuptools' 'python-build' 'python-installer' 'python-wheel' 'git')
checkdepends=('python-beautifulsoup4')
optdepends=('python-beautifulsoup4: to use the soup treebuilder')
source=("git+${url}#tag=v${pkgver}?signed")
sha256sums=('3477c9eed8d217b6a5e4a5d14e4073e14ea09f86b052df51859a8be6073573df')
b2sums=('951bb8aee49d0e90ddad78e90366262baa22aa65711d1dbcb42d49c1aadab207f01d27b3e5c5c69226dd00cec87bdb5716547c4fcb8058a3a7a1afd3b908bf58')
validpgpkeys=('3CE1780F78DD88DF45194FD706BC317B515ACE7C') # Kovid Goyal (New longer key) <kovid@kovidgoyal.net>

build() {
    cd "${srcdir}"/${_pkgname}

    python -m build --wheel --no-isolation
}

check() {
    cd "${srcdir}"/${_pkgname}
    local python_version=$(python -c 'import sys; print("".join(map(str, sys.version_info[:2])))')

    # For pytest
    PYTHONPATH="$PWD/build/lib.linux-$CARCH-cpython-$python_version" python run_tests.py
}

package() {
    cd "${srcdir}"/${_pkgname}

    python -m installer --destdir="$pkgdir" dist/*.whl
}
