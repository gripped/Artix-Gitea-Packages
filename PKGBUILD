# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Daniel Wallace <danielwallace at gtmanfred dot com>

pkgname=python-oslo-utils
pkgver=10.4.0
pkgrel=1
pkgdesc="Oslo Utility library"
arch=('any')
url="https://pypi.python.org/pypi/oslo.utils/$pkgver"
license=('Apache-2.0')
depends=('python-pbr' 'python-iso8601' 'python-oslo-i18n' 'python-netaddr'
         'python-pyparsing' 'python-packaging' 'python-yaml' 'python-psutil')
makedepends=('git' 'python-build' 'python-installer' 'python-wheel')
checkdepends=('python-testscenarios' 'python-testtools' 'python-oslotest'
              'python-ddt' 'python-stestr' 'python-cryptography' 'qemu-img')
optdepends=('python-cryptography: LUKS image inspection support')
source=("git+https://github.com/openstack/oslo.utils.git#tag=$pkgver")
sha512sums=('bc7809e1295e7008f53b8eb2da74a9c5e23af5410cfad409c852222493e7fe7843a3af2afbafad8e53431b3e42cfe7dbe65bf59fe4fab4e84adc41e7249733e7')

build() {
  cd oslo.utils
  python -m build --wheel --no-isolation
}

check() {
  cd oslo.utils
  # python-eventlet is removed: drop its test module
  rm -f oslo_utils/tests/test_eventletutils.py
  stestr run
}

package() {
  cd oslo.utils
  python -m installer --destdir="$pkgdir" dist/*.whl
}

# vim:set ts=2 sw=2 et:
