# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Maintainer: Caleb Maclennan <caleb@alerque.com>

pkgname=python-puremagic
pkgver=2.3.1
pkgrel=1
pkgdesc="A Python module that will identify a file based off it's magic numbers"
arch=(any)
url='https://github.com/cdgriffith/puremagic'
license=(MIT)
depends=(python)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-setuptools-scm
  python-wheel
)
checkdepends=(python-pytest)
source=("$pkgname::git+$url#tag=$pkgver")
sha512sums=('792dc130c5ad61e64f7c185313466db8992e5345afa9bf61995374b9d3abafcf4834ec79728d7fbb2da328e3c7dfb0f645581eea18f7d8998353cc7f8aa2062e')
b2sums=('34b12ba3b6f83d9dc86a27dbf8e3808e57936c0912283c680f41f1ac2b83b96fe4a9413626bee0dec09cb5e4f9128b90b645ef739b4c4a68774a01cefa4c680f')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  PYTHONPATH="$PWD:$PYTHONPATH" pytest -v
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
