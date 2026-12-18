# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Gordian Edenhofer <gordian.edenhofer[at]yahoo[dot]de>

pkgname=python-acme
pkgver=5.12.1
pkgrel=1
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
sha512sums=('9c2ae17c7cea5644cfb00f83888d10de3dbe44dfb5d7573720831dce67be48eabb3ec5edb32b43fda7269a812e9d95d7163be47007d29a19a4b81f46bcbe8b86')
b2sums=('6d8785a3d6659346f5adefc7cfb0293cbfafb2b375112aac51fd977b29e29a0690fb3b40be58d7bd2d72205842aa6a1a545f75319b1fa88658842c7e6ebd6143')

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
