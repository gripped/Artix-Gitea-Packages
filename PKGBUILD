# Maintainer: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Guillaume Hayot <ghayot@postblue.info>
# Contributor: Arvedui <arvedui@posteo.de>
# Contributor: Marc Plano-Lesay <marc.planolesay@gmail.com>
# Contributor: Joost Bremmer <toost.b@gmail.com>

pkgname=python-discogs-client
pkgver=2.11
pkgrel=1
pkgdesc='Python Client for the Discogs API'
arch=(any)
url=https://github.com/joalla/discogs_client
license=(BSD-2-Clause)
depends=(
  python
  python-dateutil
  python-requests
  python-oauthlib
)
makedepends=(
  git
  python-build
  python-installer
  python-setuptools
  python-wheel
)
source=("$pkgname::git+https://github.com/joalla/discogs_client.git#tag=v$pkgver")
sha512sums=('d90f628c860de99efa34fe98bc733a5caa522834a0a2ca048c34215f574cef39fd0e005641d327b165120a1e1e559491f8122260b16ec4ffc2568269a7316c62')
b2sums=('21e0321f4d0aff3a52c40ecca8a161266eb43eaa9732655cab29b96a73f2816340cfce0e7fef2d1108d1632593eb1474bde9919415fb5d0a66c15e32cdca756a')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
# vim: set ts=2 sw=2 et:
