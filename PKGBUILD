# Maintainer: Morten Linderud <foxboron@archlinux.org>
# Contributor: bonob <bonob at fastmail dot com>

pkgname=python-pytoolconfig
_name=${pkgname#python-}
pkgver=1.4.0
pkgrel=1
pkgdesc="Manage configuration for python tools, such as black and rope."
arch=('any')
url="https://github.com/bagel897/pytoolconfig"
license=('LGPL-3.0-or-later')
depends=('python' 'python-packaging')
makedepends=('python-build' 'python-installer' 'python-wheel' 'python-pdm-backend')
checkdepends=('python-docutils' 'python-pytest' 'python-sphinx' 'python-tabulate' 'python-platformdirs')
optdepends=(
	'python-platformdirs: for finding configuration dirs'
	'python-pydantic: for validation'
	'python-sphinx: for automatic documentation'
	'python-tabulate: for tables in documentation'
)
source=("$_name-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('c390c314c9dfcdd876552273e4fe8b4709ccaeb495785a9b123e81f33db5a5a0')

build() {
	cd "$_name-$pkgver"
	PDM_BUILD_SCM_VERSION=$pkgver python -m build --wheel --no-isolation
}

check() {
	local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
	cd "$_name-$pkgver"
	python -m installer --destdir=test_dir dist/*.whl
	export PYTHONPATH="$PWD/test_dir/$site_packages:$PYTHONPATH"
	pytest -vv tests
}

package() {
	cd "$_name-$pkgver"
	python -m installer --destdir="$pkgdir" dist/*.whl
}
