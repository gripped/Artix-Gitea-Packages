# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Morten Linderud <foxboron@archlinux.org>
# Contributor: Eric Bélanger <eric@archlinux.org>

pkgname=python-nbxmpp
pkgdesc="XMPP Python library"
pkgver=7.6.0
pkgrel=1
url="https://gitlab.com/gajim/python-nbxmpp"
arch=('any')
license=('GPL-3.0-only')
depends=('libsoup3' 'python' 'python-gobject' 'python-idna' 'python-precis_i18n' 'python-packaging')
makedepends=('python-build' 'python-installer' 'python-wheel' 'python-setuptools')
source=("${url}/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz")
sha256sums=('0a3706160434353ca845fa8aaaab046d8c34a9379a7a3cde08e7568630231d6b')
b2sums=('19cbf87723f16ba7ecf58b004b1069ac0cb396b97c6be2a37b0a3f1e0285735a834d4b039571b51c23405cf58af3639a917f3edbb3d4c3accbbcf5b5bc4f3dd9')

build() {
	cd "${pkgname}-${pkgver}"
	python -m build --wheel --no-isolation
}

package() {
	cd "${pkgname}-${pkgver}"
	python -m installer --destdir="${pkgdir}" dist/*.whl
}
