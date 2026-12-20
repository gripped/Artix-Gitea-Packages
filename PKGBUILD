# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Lorenz Steinert <lsteinert+aur@uraziel.de>

pkgname=python-strawberry-graphql
_pkgname=strawberry
pkgver=0.347.3
pkgrel=1
pkgdesc="A GraphQL library for Python that leverages type annotations"
url="https://strawberry.rocks"
arch=('any')
license=('MIT')
depends=('python' 'python-graphql-core'	'python-dateutil' 'python-packaging'
         'python-cross-web' 'python-rich' 'python-typing_extensions' 'python-pygments')
makedepends=('python-build' 'python-installer' 'python-uv-build')
# Both packages ship `/usr/bin/strawberry`
# See https://gitlab.archlinux.org/archlinux/packaging/packages/python-strawberry-graphql/-/work_items/86
conflicts=('strawberry')
source=("${pkgname}-${pkgver}.tar.gz::https://github.com/strawberry-graphql/strawberry/archive/refs/tags/${pkgver}.tar.gz"
        remove-uv-build-version-upperbound.patch)
sha256sums=('f6c3d97897cf2e1e8af304dbb17746415fb9efd401dbeb3798a129140f883dea'
            '0272761c912686bc4791c88947975a4f0c50be2fdb214ef36cde397915657a96')

prepare() {
	cd "${_pkgname}-${pkgver}"
	# Remove version upperbound from pyproject.toml for uv-build
	patch -Np1 -i "${srcdir}/remove-uv-build-version-upperbound.patch"
}

build() {
	cd "${_pkgname}-${pkgver}"
	python -m build --wheel --no-isolation
}

package() {
	cd "${_pkgname}-${pkgver}"
	python -m installer --destdir="${pkgdir}" dist/*.whl

	install -Dm 644 "LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
