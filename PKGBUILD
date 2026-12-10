# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=certbot-dns-google
pkgver=5.11.0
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
sha512sums=('5e43543691741ce83c563c0bdabcc08c1565762104882e66bc9f9852ec7bd306d404e5dbe549c8c7b33b7f70b551cb0269386bbd6bad395d6337cc0332c9921e')
b2sums=('07100ada0c7e55a881d85fcf15cd7aec2daaea6d72c756a7787f1b23e14b832cd763e38d569562da1b64f461fffca3220a88f3d3f5c8a46e578846d0b9341300')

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
