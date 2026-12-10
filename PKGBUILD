# Maintainer: Caleb Maclennan <caleb@alerque.com>

_pyname=pytest-remaster
pkgname=python-$_pyname
pkgver=0.2.1
pkgrel=1
pkgdesc='plugin for golden master (characterization) testing with automatic expected file regeneration'
arch=(any)
url="https://github.com/Pierre-Sassoulas/$_pyname"
license=(GPL-2.0-only)
_pydeps=()
depends=(python
         "${_pydeps[@]/#/python-}")
makedepends=(python-{build,installer,wheel}
             python-setuptools{,-scm})
checkdepends=(python-pytest)
_archive="$_pyname-$pkgver"
source=("$url/archive/v$pkgver/$_archive.tar.gz")
sha256sums=('10b4c6e42f4f395ed3bd26960c13c244fbf8aee8d4c839fbd0a0765dbbd4eb16')

prepare() {
	cd "$_archive"
	# uncouple regression tests from coverage reporting
	sed -i -e "/ini_options.addopts/d" pyproject.toml
}

build() {
	cd "$_archive"
	export SETUPTOOLS_SCM_PRETEND_VERSION=$pkgver
	python -m build -wn
}

check() {
	cd "$_archive"
	export PYTHONPATH="$PWD:$PWD/src"
	local deselected=(
		# Ditch regression tests against specific Python versions
		tests/demo_pylint/test_functional.py::test_pylint_functional_tests
	)
	pytest -v -W ignore::DeprecationWarning --color=yes ${deselected[@]/#/--deselect }
}

package() {
	cd "$_archive"
	python -m installer -d "$pkgdir" dist/*.whl
}
