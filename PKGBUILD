# Maintainer: Carl Smedstad <carsme@archlinux.org>
# Maintainer: Christian Heusel <gromit@archlinux.org>
# Maintainer: Morten Linderud <foxboron@archlinux.org>
# Contributor: Christian Hesse <mail@eworm.de>
# Contributor: Emil Lundberg <emil@emlun.se> <emil@yubico.com>

pkgname=python-fido2
pkgver=2.3.0
pkgrel=2
pkgdesc='Library for FIDO 2.0, including communication with a device over USB'
url='https://github.com/Yubico/python-fido2'
license=('custom:BSD-2-clause')
arch=('any')
depends=(
    'publicsuffix-list'
    'python'
)
makedepends=(
    'git'
    'python-build'
    'python-installer'
    'python-poetry-core'
)
checkdepends=(
    'python-cryptography'
    'python-pyscard'
    'python-pytest'
)
validpgpkeys=('20EE325B86A81BCBD3E56798F04367096FBA95E8') # Dain Nilsson <dain@yubico.com>
source=("git+https://github.com/Yubico/${pkgname}.git?signed#tag=${pkgver}")
sha256sums=('fcaa543d8946b7a189c744cdd4724fa5f8efc266cbb4363dc02030751ac2e8a8')

build() {
  cd "${srcdir}/${pkgname}"

  python -m build --wheel --no-isolation
}

check() {
  cd "${srcdir}/${pkgname}"

  python -m unittest discover -vs .
}

package() {
  cd "${srcdir}/${pkgname}"

  python -m installer --destdir="$pkgdir" dist/*.whl

  install -D -m0644 'COPYING' "${pkgdir}/usr/share/licenses/${pkgname}/COPYING"

  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  ln -vsf /usr/share/publicsuffix/public_suffix_list.dat "${pkgdir}${site_packages}/fido2/public_suffix_list.dat"
}
