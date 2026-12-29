# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=python-soupsieve
pkgver=4.1.6
pkgrel=1
pkgdesc='A CSS4 selector implementation for Beautiful Soup'
arch=(any)
url='https://github.com/facelessuser/soupsieve'
license=(MIT)
depends=(python python-beautifulsoup4)
makedepends=(
  git
  python-build
  python-installer
  python-hatchling
)
checkdepends=(
  python-pytest
  python-html5lib
  python-lxml
)
source=("$pkgname::git+$url#tag=$pkgver")
sha512sums=('3d08d15d665d36e785caac00df43a330ff43f3044f7aca2c6d4b9cab59e4e9c5b9519b0c184b019d44577750aead0a3912f3e6ebb4e017a9c5cc77024bad358e')
b2sums=('844cef4b262604dd14b6115b2d11f868e0a999746cea6a674e051d1c6e779f02923c89d9b125d09fc46fa162831f2aecfd8069a210f7756e20526301f0d8b7da')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  local pytest_options=(
    -vv
    # https://gitlab.gnome.org/GNOME/libxml2/-/issues/312
    --deselect tests/test_extra/test_soup_contains.py::TestSoupContains::test_contains_cdata_html
    --deselect tests/test_extra/test_soup_contains_own.py::TestSoupContainsOwn::test_contains_own_cdata_html
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE.md
}
