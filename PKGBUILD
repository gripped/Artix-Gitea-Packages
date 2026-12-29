# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: David Runge <dvzrv@archlinux.org>
# Contributor: Christian Rebischke <chris.rebischke@archlinux.org>
# Contributor: Lex Black <autumn-wind@web.de>
# Contributor: gardar <aur@gardar.net>
# Contributor: Morten Linderud <morten@linderud.pw>

pkgname=python-pytest-testinfra
pkgver=11.0.0
pkgrel=1
pkgdesc='Testinfra test your infrastructures'
arch=(any)
url='https://github.com/pytest-dev/pytest-testinfra'
license=(Apache-2.0)
depends=(
  python
  python-pytest
)
makedepends=(
  git
  python-build
  python-installer
  python-hatchling
  python-hatch-vcs
  python-sphinx
  python-wheel
)
checkdepends=(
  ansible
  python-paramiko
  python-pytest-xdist
  python-pywinrm
  python-tornado
)
optdepends=(
  'ansible: for tests using ansible inventories'
  'docker: for test running docker containers'
  'kubectl: for test running containers in kubernetes'
  'lxd: for test running LXC or LXD containers'
  'podman: for test running podman containers'
  'python-paramiko: for testing remote hosts'
  'python-pywinrm: for testing on Windows hosts'
  'salt: for tests using saltstack'
)
source=("$pkgname::git+$url#tag=$pkgver")
sha512sums=('f7b6c882a5c4dccd8e13f1224d5f3cad3c78d40330a9cd86dfc09b0dd30bfcc91f1aeeaa8081f4af604f954a8d58fa454b83b5f633da96a8261bed434087e133')
b2sums=('984d736c0806a02ffe9573cc3eb12ba9bb6f51f68a1ca08515abd875ee75e26bde6539ae1610685ce84c213348ed08e5362a4b2b7d6d41adbf1c632001844275')

build() {
  cd "$pkgname"

  export SETUPTOOLS_SCM_PRETEND_VERSION="$pkgver"

  # build wheel
  python -m build --wheel --no-isolation

  # install to temporary directory
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  python -m installer --destdir="$PWD/tmp_install" dist/*.whl

  # build man page
  PYTHONPATH="$PWD/tmp_install$site_packages" make -C doc man
}

check() {
  local pytest_options=(
    -vv
  )

  cd "$pkgname"

  # install to temporary location
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  python -m installer --destdir=test_dir dist/*.whl

  # We don't have salt in the repos
  pytest_options=(
    -k 'not test_backend_importables'
  )

  PYTHONPATH="test_dir/$site_packages:$PYTHONPATH" pytest "${pytest_options[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # man pages
  install -vDm644 -t "$pkgdir/usr/share/man/man1" doc/build/man/*.1

  # documentation
  install -vDm644 -t "$pkgdir/usr/share/doc/$pkgname" {CHANGELOG,CONTRIBUTING,README}.rst
}
