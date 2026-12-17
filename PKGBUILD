# Maintainer: Jelle van der Waa <jelle@archlinux.org>
# Contributor: Husam Bilal <husam212 AT gmail DOT com>

_name=infinity
pkgname="python-${_name}"
pkgver=1.5
pkgrel=10
pkgdesc='All-in-one infinity value for Python. Can be compared to any object.'
url='https://github.com/kvesteri/infinity'
depends=('python')
checkdepends=('python-pytest')
makedepends=('python-build' 'python-installer' 'python-setuptools' 'python-wheel')
license=('BSD-3-Clause')
arch=('any')
source=("https://pypi.python.org/packages/source/i/${_name}/${_name}-${pkgver}.tar.gz"
        "infinity-1.5-drop-six.patch")
sha512sums=('d61c16fe08749dab050ffb17f8cb392b22ef0c409d736625820419859a0533e067d04a3244e937cf968b40eb02d6bcecb0f80525797dc372eba7205836bad9cb'
            'bd002602604e80c64667b5e5eb886a89bde5adc0b8d399de8b5e40a0f48f3a5e00e11d557185307bd40a2132d5e6fc4ee87487f2ee34dc81bb40fb4e0fb1e964')

prepare() {
  cd "${srcdir}/${_name}-${pkgver}"
  patch -Np1 -i ../infinity-1.5-drop-six.patch
}

build() {
  cd "${srcdir}/${_name}-${pkgver}"
  python -m build --wheel --no-isolation
}

check() {
  cd "${srcdir}/${_name}-${pkgver}"
  py.test .
}

package() {
  cd "${srcdir}/${_name}-${pkgver}"
  python -m installer --destdir="${pkgdir}" dist/*.whl
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
