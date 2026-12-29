# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-clevercsv
pkgver=0.9.0
pkgrel=1
pkgdesc="A Python package for handling messy CSV files"
url="https://github.com/alan-turing-institute/CleverCSV"
license=('MIT')
arch=('x86_64')
depends=('python-chardet' 'python-regex' 'python-packaging')
makedepends=('git' 'python-setuptools' 'python-build' 'python-installer' 'python-wheel')
optdepends=('python-pandas' 'python-tabview' 'python-wilderness' 'python-faust-cchardet')
checkdepends=('python-pytest' 'python-pandas' 'python-tabview' 'python-wilderness'
              'python-faust-cchardet' 'python-termcolor')
source=("git+https://github.com/alan-turing-institute/CleverCSV.git#tag=v$pkgver")
sha512sums=('15705bbf05d755a5b43b8bffdcc38c45d895b514edc3f1a5bbb9ec175f8b75115a2755b5ec0873b763e77e41251fa8017bfd585736c20c71aebd92ed584057f2')

build() {
  cd CleverCSV
  python -m build --wheel --no-isolation
}

check() {
  cd CleverCSV
  local python_version=$(python -c 'import sys; print("".join(map(str, sys.version_info[:2])))')
  # chardet 6 and faust-cchardet disagree with these upstream encoding expectations.
  PYTHONPATH="build/lib.linux-${CARCH}-cpython-${python_version}" pytest \
    --deselect tests/test_unit/test_console.py::ConsoleTestCase::test_standardize_target_encoding2 \
    --deselect tests/test_unit/test_encoding.py::EncodingTestCase::test_encoding_cchardet_decodable_fallback \
    --deselect tests/test_unit/test_encoding.py::EncodingTestCase::test_encoding_chardet \
    --deselect tests/test_unit/test_encoding.py::EncodingTestCase::test_encoding_late_non_ascii
}

package() {
  cd CleverCSV
  python -m installer --destdir="$pkgdir" dist/*.whl
  mkdir "$pkgdir"/usr/share
  mv "$pkgdir"/usr/man "$pkgdir"/usr/share/man 

  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
