# Maintainer: marzosh <marzosh@artixlinux.org>
# Contributor: artist for Artix Linux

pkgname=moksha-theme-arc-dark
pkgver=0.8.14.r0.gc794f70
_commit=c794f705f189d20f924a271245925bb787837d63 # master 2026-11-21
_pkgname2=MokshaArcDark
_pkgname3=arc-dark
_pkgname4=src
pkgrel=1
pkgdesc="Moksha Arc Dark theme"
arch=('any')
url="https://github.com/thewaiter"
license=('GPL-3.0-only')
makedepends=('git' 'efl')
source=("git+${url}/${_pkgname2}.git#commit=$_commit")
sha256sums=('SKIP')
options=("!strip")

build() {
  cd "${srcdir}/${_pkgname2}/"
  make
}

package() {
  install -Dm644 "${srcdir}/${_pkgname2}/README.md" \
    "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/${_pkgname2}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  install -Dm644 "${srcdir}/${_pkgname2}/${_pkgname2}.edj" \
    "${pkgdir}/usr/share/enlightenment/data/themes/${_pkgname2}.edj"

  install -d -m755 "${pkgdir}/usr/share/elementary/themes"
  ln -sf "../../enlightenment/data/themes/${_pkgname2}.edj" \
    "${pkgdir}/usr/share/elementary/themes/${_pkgname2}.edj"
}
