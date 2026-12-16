# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=certbot-dns-google
pkgver=5.12.0
pkgrel=1
pkgdesc='Google Cloud DNS Authenticator plugin for Certbot'
arch=(any)
license=(Apache-2.0)
url='https://pypi.python.org/pypi/certbot-dns-google'
depends=(
  "certbot=$pkgver"
  "python-acme=$pkgver"
  python-google-api-python-client
  python-httplib2
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-wheel
)
checkdepends=(python-pytest)
# git repository is used because certbot is a huge monorepo and it's easier to
# share the entire repository across all certbot related packages than a few
# hundred tarballs.
_repo='github.com-certbot-certbot'
source=("$_repo::git+https://github.com/certbot/certbot#tag=v$pkgver")
sha512sums=('dd08196d8fb1bde2897964bbc79b700b8a451665dbca285757c280c884edc1d346f1172a8d944ecbc5a0b2f4ba0a3a300579fb3444c33cec708ea683f31c1f6e')
b2sums=('111f7d9f44c4af1940bc09671628d39c38a2729f1a6aacdfe15d83ec560c086277c8b00b01392191d832e68f7597a6a9132e6d827a0bdbf74ff4d5380aa7976c')

build() {
  cd "$_repo/$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$_repo/$pkgname"

  local pytest_options=(
    -vv
    -W ignore::cryptography.utils.CryptographyDeprecationWarning
    # https://github.com/certbot/certbot/issues/9606
    -W ignore::DeprecationWarning
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$_repo/$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl
}
