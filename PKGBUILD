# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Chih-Hsuan Yen <yan12125@archlinux.org>
# Modified from aur/python2-pytrie; original maintainership info:
# Contributor: dseg

pkgname=python-pytrie
pkgver=0.5.0
pkgrel=1
pkgdesc='A pure Python implementation of the trie data structure'
arch=(any)
url='https://github.com/gsakkis/pytrie'
license=(BSD-3-Clause)
depends=(
  python
  python-sortedcontainers
)
makedepends=(
  git
  python-build
  python-installer
  python-uv-build
)
checkdepends=(python-pytest)
source=(
  "$pkgname::git+$url#tag=$pkgver"
  no-cov.patch
)
sha512sums=('0042dc03817ea30fd29a94db1b964bb83ac2a2b3ac2d6eaeff0e5064250be5212304f9effc8032939a2d7f9723d9be26724f435fce683648b2aa0a11bd4db23a'
            '0a210f28e269f0ef4e17c950218ed45fe77f52761066ac50d67f6849b802396d1d831a56f9189962f9a4fcd7c6afb30eb18ba45a9d90f1b0692922fefc7b1dd3')
b2sums=('cee1c56653ba2fca687b2b46f5e1b4e3fc14f9b5a45c446f86992a53ebff4ab1bdcca870ffb3f305be996ba0e5c6c4637a49cb64345c0ee76642a1802bd01513'
        '653a7552535dc191cc41c615ffdc98edd4fb95cfc3790933175e63ad8a76f9349943c19519015f429da9512dda682f38f05915b800a39ef9e79f956bfc7d2ffc')

prepare() {
  cd "$pkgname"

  patch -p1 -i "$srcdir/no-cov.patch"
}

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  # temporary install
  python -m installer --destdir="$(pwd)/tmp" dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PYTHONPATH="$(pwd)/tmp/$site_packages"

  local pytest_options=(
    -vv
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
