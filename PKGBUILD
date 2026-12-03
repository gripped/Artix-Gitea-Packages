# Maintainer: Sven-Hendrik Haase <svenstaro@archlinux.org>
# Contributor: Christoph W <c w e g e n e r at gmail dot com>

pkgname=python-requests-credssp
_module='requests-credssp'
pkgver=2.1.0
pkgrel=1
pkgdesc="HTTPS CredSSP authentication with the requests library"
url="https://github.com/jborean93/requests-credssp"
depends=('python' 'python-pyopenssl' 'python-requests' 'python-ntlm-auth' 'python-pyspnego')
makedepends=('python-build' 'python-installer' 'python-setuptools' 'python-wheel')
license=('MIT')
arch=('any')
source=("${pkgname}-${pkgver}.tar.gz::https://github.com/jborean93/requests-credssp/archive/v${pkgver}.tar.gz")
sha512sums=('93d244c063cd31ddd860e578484af96d036874d004c8af04dc850863555898054984475e86693023f826b382086b99bdbea390821fdc3d03e72427b87f76911a')

build() {
    cd "${_module}-${pkgver}"
    python -m build --wheel --no-isolation
}

package() {
    cd "${_module}-${pkgver}"
    python -m installer --destdir="${pkgdir}" dist/*.whl
}
