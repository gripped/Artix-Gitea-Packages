# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=python-josepy
pkgver=2.4.0
pkgrel=1
pkgdesc='JOSE protocol implementation in Python'
arch=('any')
url='https://github.com/certbot/josepy'
license=('Apache-2.0')
depends=(
  'python'
  'python-cryptography'
)
makedepends=(
  'git'
  'python-build'
  'python-installer'
  'python-poetry-core'
)
checkdepends=('python-pytest')
source=(
  "$pkgname::git+$url#tag=v$pkgver"
  'no-thanks-poetry.patch'
)
sha512sums=('c66c59b749e6cb810245b67a4988f0c1e76f44029760707ebe08b80d35682938e69d373fb1ad4e59322f1436703be28f87acd36838ee10945de21987d9091b05'
            '5fc9682dbb93a3af76bb07653ec873c40a2acad24484ce64babde7d342390439efad018d5b5fda88df7338b562ba88d4254a32bda77bd1e981a0b312218e9bc8')
b2sums=('c63f3a16a29389e58c334f986f5fcbaa09cfbdaddae1e2b2b15cb5db63c43d87d5e9328128bfe09aeaa8f070074154d7769b8bf65ff8e36a5a53f1cee486d3ef'
        'b7bf362e953247424fadea853b3c7be9977021b7d109d240ced847b9271c739e6dfcf8025efbdd9bb746dc42e21905cb1c9c93982d4e39dab60354ab06c6e76a')

prepare() {
  cd "$pkgname"

  # poetry strikes again
  # https://github.com/certbot/josepy/issues/172
  patch -p1 -i "$srcdir/no-thanks-poetry.patch"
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
    -W ignore::cryptography.utils.CryptographyDeprecationWarning
    -W ignore::DeprecationWarning
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl
}
