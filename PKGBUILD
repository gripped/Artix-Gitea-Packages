# Maintainer: Torsten Keßler <tpkessler@archlinux.org>
pkgname=safeint
pkgver=3.0.29
pkgrel=1
pkgdesc="class library for C++ that manages integer overflows"
arch=("any")
url="https://github.com/dcleblanc/SafeInt"
license=("MIT")
depends=()
makedepends=()
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz")
sha256sums=('0202f9d7563ee6d5de373fc9a542108fa3044cc080416d7bed1b922cc219f7a3')

package() {
	cd SafeInt-${pkgver}
	local _header
	for _header in SafeInt.hpp safe_math.h safe_math_impl.h; do
		install -vDm644 ${_header} "${pkgdir}"/usr/include/${_header}
	done
	install -vDm644 LICENSE "${pkgdir}"/usr/share/licenses/${pkgname}/LICENSE
}
