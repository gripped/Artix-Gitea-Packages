# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Gordian Edenhofer <gordian.edenhofer[at]yahoo[dot]de>

pkgname=python-acme
pkgver=5.11.0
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
sha512sums=('5e43543691741ce83c563c0bdabcc08c1565762104882e66bc9f9852ec7bd306d404e5dbe549c8c7b33b7f70b551cb0269386bbd6bad395d6337cc0332c9921e')
b2sums=('07100ada0c7e55a881d85fcf15cd7aec2daaea6d72c756a7787f1b23e14b832cd763e38d569562da1b64f461fffca3220a88f3d3f5c8a46e578846d0b9341300')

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
