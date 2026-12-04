# Maintainer: marzosh <marzosh@artixlinux.org>
# Contributor: artist for Artix Linux

pkgname=moksha-theme-green
pkgver=1.17.10.r0.g722766e
_commit=722766ef45cc9e0bb80d4b49779fee62aaa428e2 # master 2026-11-17
_pkgname2=MokshaGreen
_pkgname3=$_pkgname2
_pkgname4=Icons-Moksha-Green
pkgrel=3
pkgdesc="Moksha Green theme"
arch=('any')
url="https://github.com/thewaiter"
license=('Imlib2')
depends=('bash')
makedepends=('git' 'efl')
source=("git+${url}/${_pkgname2}.git#commit=$_commit"
        "LICENSE")
sha256sums=('9e85f7a12480da9841729ad5019e571f285370c39dbae40d04cc3f32fd9b3b02'
            'c7937410c48066984c66bd41f01066cda3429e03808868a48a1d8f6348a41f87')
options=("!strip")

build() {
  cd "${srcdir}/${_pkgname2}/${_pkgname3}/"
  ./build.sh
}

package() {
  install -Dm644 "${srcdir}/${_pkgname2}/README.md" \
    "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  install -Dm644 "${srcdir}/${_pkgname2}/${_pkgname3}.edj" \
    "${pkgdir}/usr/share/enlightenment/data/themes/${_pkgname3}.edj"

  install -d -m755 "${pkgdir}/usr/share/elementary/themes"
  ln -sf "../../enlightenment/data/themes/${_pkgname3}.edj" \
    "${pkgdir}/usr/share/elementary/themes/${_pkgname3}.edj"

  install -d -m755 "${pkgdir}/usr/share/icons/${_pkgname4}"
  cp -r "${srcdir}/${_pkgname2}/${_pkgname3}-Icons/." \
    "${pkgdir}/usr/share/icons/${_pkgname4}/"

  install -d -m755 "${pkgdir}/usr/share/themes/${_pkgname2}"
  cp -r "${srcdir}/${_pkgname2}/${_pkgname3}-GTK/." \
    "${pkgdir}/usr/share/themes/${_pkgname2}/"
}
