# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Maintainer: Caleb Maclennan <caleb@alerque.com>
# Contributor: Timothy Redaelli <timothy.redaelli@gmail.com>
# Contributor: Francois Boulogne <fboulogne at april dot org>

pkgname=python-qrcode
pkgver=8.3.1
pkgrel=1
pkgdesc='Python library to generate QR codes'
arch=(any)
url="https://github.com/lincolnloop/$pkgname"
license=(BSD-3-Clause)
depends=(python)
optdepends=('python-pillow: faster but not python native backend'
            'python-pypng: png support')
makedepends=(git python-{build,installer}
             python-poetry-core)
checkdepends=(python-pillow
              python-pypng
              python-pytest)
source=("git+$url.git#tag=v$pkgver")
sha512sums=('9c46ec4bf8f9125952a822debf9858db2f94d5aa386d660acfa3933cf76439c10c4828fc941ebde4429f3451424d5070910d51159077e3df5151689c1e145f52')

build() {
	cd "$pkgname"
	python -m build -wn
}

check() {
	cd "$pkgname"
	python -m venv --system-site-packages --without-pip "$srcdir/test-env"
	"$srcdir/test-env/bin/python" -m installer dist/*.whl
	"$srcdir/test-env/bin/python" -m pytest
}

package() {
	cd "$pkgname"
	python -m installer -d "$pkgdir" dist/*.whl
	install -Dm0644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
