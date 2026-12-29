# Maintainer: Johannes Löthberg <johannes@kyriasis.com>
# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: Daniel Wallace <danielwallace at gtmanfred dot com>
# Contributor: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: karnath <karnathtorjian@gmail.com>

pkgname=zathura-djvu
pkgver=2026.12.22
pkgrel=1
pkgdesc="DjVu support for Zathura"
url="https://pwmt.org/projects/zathura-djvu/"
arch=('x86_64')
license=('Zlib')
depends=('djvulibre' 'zathura')
makedepends=('meson' 'ninja' 'appstream' 'desktop-file-utils')
source=("${pkgname}-${pkgver}.tar.gz::https://github.com/pwmt/${pkgname}/archive/refs/tags/${pkgver}.tar.gz")
sha512sums=('b75a3928cdff6a51a4ed2fc3a7e512a97c66a5fac3f1914fa8c2efa18ba23367fe3ad7ddfc5fbecb73dbff27c089ed6f22eeb93c5f584e8e36f6d2a0f416c57e')

build() {
        cd "${pkgname}-${pkgver}"
        artix-meson build
        ninja -C build
}

check() {
	cd "${pkgname}-${pkgver}"
	meson test -C build --print-errorlogs
}

package() {
        cd "${pkgname}-${pkgver}"
        DESTDIR="${pkgdir}" ninja -C build install
        install -Dm 664 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
