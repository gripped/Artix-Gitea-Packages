# Maintainer: Alexander F Rødseth <xyproto@archlinux.org>
# Maintainer: Morten Linderud <foxboron@archlinux.org>
# Contributor: Thomas Dziedzic <gostrc@gmail.com>
# Contributor: Chris Baker <baker.chris.3@gmail.com>

pkgname=python-nltk
pkgver=3.10.4
pkgrel=1
pkgdesc='Natural language processing in Python'
arch=('any')
url='https://www.nltk.org/'
license=('Apache-2.0')
depends=('python-yaml' 'python-click' 'python-regex')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel')
checkdepends=('nltk-data' 'python-requests' 'python-regex')
optdepends=('nltk-data: test data'
	    'python-numpy: used for calculations'
	    'python-matplotlib: used for plotting')
source=(git+https://github.com/nltk/nltk#tag=v$pkgver)
sha256sums=('dff731bfbc9551bb4fb509193c7f06b12b61117a4346780d7a595f8b3ac5551e')

build() {
  cd nltk
  python -m build --wheel --no-isolation
}

# Need to fix the nltk-data split
#check(){
#  cd nltk-$pkgver
#  python ./nltk/test/runtests.py
#}

package() {
  cd nltk
  python -m installer --destdir="$pkgdir" dist/*.whl
}
