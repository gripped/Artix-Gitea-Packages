# Maintainer: Jakub Klinkovský <lahwaacz at archlinux dot org>

_name=altair
pkgname=python-$_name
pkgver=6.4.0
pkgrel=1
pkgdesc="Declarative statistical visualization library for Python"
arch=(any)
url="https://altair-viz.github.io/"
license=(BSD-3-Clause)
depends=(
  python
  python-jinja
  python-jsonschema
  python-narwhals
  python-packaging
  python-typing_extensions
)
makedepends=(
  python-build
  python-hatchling
  python-installer
  python-versioningit
  python-wheel
)
checkdepends=(
  ipython
  python-anywidget
  python-mistune
  python-numpy
  python-pandas
  python-polars
  python-pytest
  python-pytest-xdist
  python-vl-convert
)
optdepends=(
  'python-anywidget: for using JupyterChart widget'
  'python-numpy: for NumPy and Pandas imports'
  'python-pandas: for Pandas imports'
  'python-polars: for Polars imports'
  'python-pyarrow: for PyArrow imports'
  'python-vl-convert: PNG and SVG export via Vega-Lite specifications'
)
source=($_name-$pkgver.tar.gz::https://github.com/vega/altair/archive/refs/tags/v$pkgver.tar.gz)
b2sums=('22e57ef5d899bd95767bf8e80764e897c1d94771728b13cf815e6637259b247a620f5fb91c4711ba43094ede88da9a8699e248d0cc92395e5eff2b432f6717be')

build() {
  cd $_name-$pkgver
  python -m build --wheel --no-isolation
}

check() {
  local pytest_options=(
    -vv
    -W ignore::DeprecationWarning
    -m "not slow"
    # skip dataset tests (remote fetching from vega-datasets)
    --deselect tests/test_datasets.py
    # examples are out of sync due to pandas 3 migration, causing the test to fail with pandas 2
    # https://github.com/vega/altair/pull/4010
    --deselect tests/test_examples.py
    # ValueError: Unexpected character found when decoding object value
    --deselect tests/utils/test_schemapi.py::test_chart_validation_errors
  )

  cd $_name-$pkgver
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest "${pytest_options[@]}" tests
}

package() {
  cd $_name-$pkgver
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -vDm 644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
  install -vDm 644 README.md -t "$pkgdir"/usr/share/doc/$pkgname/
}
