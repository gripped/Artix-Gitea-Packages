# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: ELmoussaoui Bilal <bil.elmoussaoui@gmail.com>

pkgname=python-pyotp
_pkgname=pyotp
pkgver=2.12.4
pkgrel=1
pkgdesc='Python library for generating and verifying one-time passwords'
url='https://pyotp.readthedocs.io/'
arch=(any)
license=(MIT)
depends=(python)
makedepends=(
  git
  python-build
  python-installer
  python-hatchling
  python-hatch-vcs
  python-sphinx
  python-guzzle-sphinx-theme
  python-sphinxext-opengraph
)
options=(!makeflags)
source=("git+https://github.com/pyotp/pyotp#tag=v$pkgver")
sha512sums=('e2af5f3387056742f2c1f539d5093f5506737e1324130c648512d01ed1f80168188401fe26899b489ea0e2d78cb3092b91590adcab0ecfa1c343ed9c9f8c7f1a')
b2sums=('c05675565e8d4134d2cab2bf1cb963184135a9f240c5ff77aff7b73661d114c6e58e371df5f16cb2b107f753dec1c2e5c3104d275e5b7796074e67a32c232dcd')

build() {
  cd ${_pkgname}
  python -m build --wheel --skip-dependency-check --no-isolation
  sphinx-build -b text docs docs/_build/text
  sphinx-build -b man docs docs/_build/man
}

check() {
  cd ${_pkgname}
  python -m unittest -v
}

package() {
  cd ${_pkgname}
  python -m installer --destdir="${pkgdir}" dist/*.whl

  # documentation
  install -Dm 644 README.rst ./docs/_build/text/*.txt -t "${pkgdir}/usr/share/doc/${pkgname}"

  # man page
  install -Dm 644 ./docs/_build/man/${_pkgname}.1 -t "${pkgdir}/usr/share/man/man1"
  ln -s /usr/share/man/man1/${_pkgname}.1.gz "${pkgdir}/usr/share/man/man1/${pkgname}.1.gz"

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}

# vim: ts=2 sw=2 et:
