# Maintainer: Robin Candau <antiz@archlinux.org>
# Contributor: robertfoster

pkgname=distrobox
pkgver=2.0.0
pkgrel=2
pkgdesc="Use any linux distribution inside your terminal."
url="https://distrobox.it"
arch=('x86_64')
license=('GPL-3.0-only')
depends=('bash' 'hicolor-icon-theme')
makedepends=('git' 'go')
checkdepends=('dash')
optdepends=('docker: Docker support'
	    'podman: Podman support')
source=("git+https://github.com/89luca89/distrobox.git#tag=${pkgver}"
	'drop_test_sudo.patch')
sha256sums=('52a3da2ff777a3f88060f30019bd0df133101d920f256124ea007bc808a8d1cf'
            '92cd421b86fb0af5b9efdb06e9330000cbde9cfc959cdccfa70f50b3bfcf4df0')

prepare() {
	cd "${pkgname}"
	# Drop test requiring sudo
	patch -Np1 -i "${srcdir}/drop_test_sudo.patch"
}

build() {
	cd "${pkgname}"
	make build
}

check() {
	cd "${pkgname}"
	make test
}

package() {
	cd "${pkgname}"
	make PREFIX=/usr DESTDIR="${pkgdir}" install
}
