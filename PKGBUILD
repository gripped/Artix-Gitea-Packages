# Maintainer: Filipe Laíns (FFY00) <lains@archlinux.org>
# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=python-multipart
pkgver=2.0.2
pkgrel=1
pkgdesc='Parser for multipart/form-data'
arch=(any)
url='https://github.com/defnull/multipart'
license=(MIT)
depends=(python)
makedepends=(
  git
  python-build
  python-installer
  python-flit-core
)
checkdepends=(python-pytest)
source=(
  "$pkgname::git+$url#tag=v$pkgver"
  remove-version-constraints.patch
)
sha512sums=('4137c9b769312937d99d024771bb1b42cb240be3db8a652e286779567bf44c2c1b12993273a1a35f71bd89622b795e04e2bc794fae02a70efc88dd1b44d208dc'
            '07b8c04a06554ec7cb34a993655eb3b06807c4dbaf454fd211599a648d9e9a11efd5a3d5075182d294f8f94c73daf8c2baa5b65dd4ed40bc7a985d2e2a740d5e')
b2sums=('632174b7be674af412805281c758298a65eb0e45374a5415e94677aa481a0fa4e2e37b30ea7964045c8376bce1532226a7b967dd975e281337b94c8677de374a'
        '834aed3057f544e64f7fe927fc56ac093cc0c20668e701c3fbdae2369ae5e88bf00a58ce0d1d022471aabbceeda0d81723535c332d9b7ebe59f7bf253e7a90e0')

prepare() {
  cd "$pkgname"

  patch -p1 -i "$srcdir/remove-version-constraints.patch"
}

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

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

# vim:set ts=2 sw=2 et:
