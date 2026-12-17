# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Maintainer: Robin Candau <antiz@archliunx.org>

_pkgname=precis_i18n
pkgname=python-precis_i18n
pkgver=1.1.3
pkgrel=1
pkgdesc='PRECIS framework (RFC 8264, RFC 8265, RFC 8266)'
url='https://github.com/byllyfish/precis_i18n'
arch=('any')
license=('MIT')
depends=('python')
makedepends=('python-setuptools' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-pytest')
source=("${url}/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz")
sha512sums=('6350a81c3da56cacc6a23e1dfeae504eace635d08b3b85a18cc34bc7099d5acccc8bc92dd7aa7cf86e86630134aaf8a7e73b87e00ebac39e00925a5650ebe062')
b2sums=('ded5245c547d053dd51422218eb923d6d5eb0e7bdb340532ca4b2a2fcc6d76e9b143262c24507becec977228ad9bd787241f08c7d514919bb0f1db7491845148')

build() {
  cd "${_pkgname}-${pkgver}"
  python -m build --wheel --no-isolation
}

check() {
  cd "${_pkgname}-${pkgver}"
  pytest
}

package() {
  cd "${_pkgname}-${pkgver}"
  python -m installer --destdir="${pkgdir}" dist/*.whl
  install -Dm 644 LICENSE.txt -t "${pkgdir}/usr/share/licenses/${pkgname}"
  install -Dm 644 README.md CHANGELOG.md -t "${pkgdir}/usr/share/doc/${pkgname}"
}

# vim: ts=2 sw=2 et:
