# Maintainer: Antonio Rojas <arojas@archlinux.org>
# Contributor: Kyle Keen <keenerd@gmail.com>

pkgname=jupyter-nbconvert
_name=nbconvert
pkgver=7.18.0
pkgrel=1
pkgdesc='Jupyter Notebook Conversion'
arch=(any)
url='https://pypi.python.org/pypi/nbconvert'
license=(BSD-3-Clause)
depends=(
  ipython
  jupyter-nbclient
  jupyter-nbformat
  jupyterlab-pygments
  python
  python-beautifulsoup4
  python-defusedxml
  python-jinja
  python-jupyter-client
  python-jupyter-core
  python-markupsafe
  python-mistune
  python-packaging
  python-pandocfilters
  python-pygments
  python-tornado
  python-traitlets
  python-turbohtml
)
makedepends=(
  git
  python-build
  python-hatchling
  python-installer
)
checkdepends=(
  inkscape
  pandoc
  python-flaky
  python-ipywidgets
  python-playwright
  python-pytest
  texlive-fontsrecommended
  texlive-latexextra
  texlive-plaingeneric
  texlive-xetex
)
optdepends=(
  'pandoc: non-html conversion output'
  'python-playwright: for webPDF conversion support'
)
source=(
  git+https://github.com/jupyter/nbconvert#tag=v$pkgver
)
sha256sums=('a3adf6d09717861e0a61bcce2b4868f83bea9685a2f86c8fc4cb012da2c86f7b')

build() {
  cd nbconvert
  python -m build --wheel --no-isolation
}

check() {
  cd nbconvert
  python -m venv --system-site-packages test-env
  test-env/bin/python -m pip install -e .
  # disable tests that download chromium and (probably) require a graphical session
  test-env/bin/python -m pytest -v -k 'TestWebPDFExporter and not (test_export or test_webpdf_without_pyppeteer)' -W ignore::DeprecationWarning
  test-env/bin/python -m pytest -v -k 'TestNbConvertApp and not test_webpdf_with_chromium' -W ignore::DeprecationWarning
  # run all remaining tests
  test-env/bin/python -m pytest -v -k 'not TestWebPDFExporter and not TestNbConvertApp' --ignore=tests/exporters/test_webhtml.py -W ignore::DeprecationWarning
}

package() {
  cd nbconvert
  python -m installer --destdir="$pkgdir" dist/*.whl

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname
}
