# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Thomas S Hatch <thatch45@gmail.com>
# Contributor: shamrok <szamrok@gmail.com>
# Contributor: scj <scj archlinux us>

pkgname=python-levenshtein
pkgver=0.27.6
pkgrel=1
pkgdesc='Python extension for computing string edit distances and similarities'
arch=(x86_64)
url='https://github.com/rapidfuzz/Levenshtein'
license=(GPL-2.0-or-later)
depends=(
  glibc
  libgcc
  libstdc++
  python
  python-rapidfuzz
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-scikit-build-core
  cython
  rapidfuzz-cpp
)
checkdepends=(python-pytest)
source=(
  "$pkgname::git+$url#tag=v$pkgver"
  remove-version-constraints.patch
)
sha512sums=('8d2cded418a2c8f03c2664d2c7adfef00819a19fe7bd205dedce40718bc0c582b236e72d3e1ff74ef652262b925d67f226cf250ba0b5422f4c2f0599866d35dc'
            '391f2459ec188e77eacdf92eae24a38642e4173c1bebd7d8c59d1d224ccd64025add68e28c15d3013e7fdea78ccaef70d825653f6cb703945a63d079bbc8270e')
b2sums=('1186e04d8daba578d59af16da36bde185653b293ad8dd15a8cdcf9c90f6e1ccac701e108b4dee9dc057e185114757d641c0b1c3737408e64f81d32b7adbecae5'
        'b09ef8933ccc09792ad4864260615cbce17b853e3e995134acb48294dd1dd2227932511d5a1f695494232099cf38bd1860ae434c53f2409c9660937cf6137050')

prepare() {
  cd "$pkgname"

  patch -p1 -i "$srcdir/remove-version-constraints.patch"
  sed -e 's|-m cython|-m cython --cplus|g' -i src/Levenshtein/CMakeLists.txt # Fix build with cython 3.2
}
build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")

  # install to temporary directory
  python -m installer --destdir="$PWD/tmp_install" dist/*.whl

  PYTHONPATH="$PWD/tmp_install$site_packages" pytest -v
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl
}
