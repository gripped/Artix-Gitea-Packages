# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Gordian Edenhofer <gordian.edenhofer[at]yahoo[dot]de>

pkgname=python-acme
pkgver=5.12.0
pkgrel=1.1
pkgdesc='ACME protocol implementation in Python'
arch=(any)
license=(Apache-2.0)
url='https://github.com/certbot/certbot'
depends=(
  python
  python-cryptography
  python-josepy
  python-pyopenssl
  python-pyrfc3339
  python-requests
)
makedepends=(
  git
  python-build
  python-installer
  python-wheel
  python-setuptools
  python-sphinx
  python-sphinx_rtd_theme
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
  cd "$_repo/acme"

  python -m build --wheel --no-isolation

  # temporary install for documentation
  python -m installer --destdir="$(pwd)/tmp" dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PYTHONPATH="$(pwd)/tmp/$site_packages"

  # create man page
  make -C docs man

  # remove tmp so tests pass
  unset PYTHONPATH
  rm -rf tmp
}

check() {
  cd "$_repo/acme"

  local pytest_options=(
    -vv
    --deselect tests/checkers.py
    -W ignore::cryptography.utils.CryptographyDeprecationWarning
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$_repo/acme"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # man pages
  install -vDm644 -t "$pkgdir/usr/share/man/man1" docs/_build/man/*.1
}
