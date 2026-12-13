# Maintainer: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: ELmoussaoui Bilal <bil.elmoussaoui@gmail.com>

pkgname=python-pyotp
_pkgname=pyotp
pkgver=2.12.5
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
sha512sums=('820ce3410370be1a83bc6debb305c0fcb8e535c5a1bd73affdf989495c252306e7def2af6dc509177a47aea4dbbab9026f9860531a683af21df14f06c0b1ec98')
b2sums=('e61cc4f236014d4a3d4d90b3c1689478569a9313ca9da1a82aeb97d5bd9c77b34e3c669e4b71b6410b3f96abc60ca292e070e6e70eb7472a3eb1499d844ed46d')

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
