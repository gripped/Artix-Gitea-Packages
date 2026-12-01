# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Gordian Edenhofer <gordian.edenhofer[at]yahoo[dot]de>

pkgname=python-pyrfc3339
pkgver=2.1.2
pkgrel=1
pkgdesc="Parses and generates RFC 3339-compliant timestamps using Python datetime.datetime objects."
arch=('any')
license=('MIT')
url="https://github.com/kurtraschke/pyRFC3339"
depends=('python')
makedepends=('git' 'python-setuptools' 'python-setuptools-scm' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-pytest')
source=("git+https://github.com/kurtraschke/pyRFC3339.git#tag=v$pkgver")
sha512sums=('5a1c8c3125a2074125676cfa498fe592eb4e3d2f8f680ad707f604a5e5732f18b1da49f00ef5aa340a03c097696f16df161e8cf0641a23a751617e580fef46cd')

build() {
  cd pyRFC3339
  python -m build --wheel --no-isolation
}

check() {
  cd pyRFC3339
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest --doctest-modules
}

package() {
  cd pyRFC3339
  python -m installer --destdir="$pkgdir" dist/*.whl
  install -D -m644 LICENSE.txt "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.txt"
}
