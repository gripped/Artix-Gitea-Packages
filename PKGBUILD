# Maintainer: Gaetan Bisson <bisson@archlinux.org>
# Contributor: damir <damir@archlinux.org>
# Contributor: Gan Lu <rhythm.gan@gmail.com>

pkgname=scim
pkgver=1.5.0
pkgrel=1
pkgdesc='Input method user interface and development platform'
url='https://github.com/scim-im/scim'
license=('LGPL')
arch=('x86_64')
depends=('gtk3' 'gtk4' 'libdbusmenu-glib' 'libelf')
makedepends=('git')
source=(
	"git+https://github.com/scim-im/scim.git#tag=$pkgver"
	# GCC 16 rejects the unprototyped TransportSW.checkAddr callback.
	'fix-checkaddr-prototype.patch'
)
sha512sums=('6635c34f5c9597f35d287825632de9b208183578288a128393ae4a4ac5f9873c5ca261b03cacd7264bb7ce5285969d99e26ebf51839cee32894979f479d0eed9'
            '072b3f3e20602ba64608791a491acac4bd149f1451f8c931aab0269e6bb8d38907ecd2b4e2a1891ddd665480e232d259b680a2eefda4feb33706d3b1cfda82f3')

backup=('etc/scim/config' 'etc/scim/global')

prepare() {
	cd "${srcdir}/${pkgname}"
	patch -Np1 -i "${srcdir}/fix-checkaddr-prototype.patch"
	./bootstrap
}

build() {
	cd "${srcdir}/${pkgname}"
	./configure \
		--prefix=/usr \
		--sysconfdir=/etc
	sed -i -e 's/ -shared / -Wl,-O1,--as-needed\0/g' libtool
	make
}

package() {
	cd "${srcdir}/${pkgname}"
	make DESTDIR="${pkgdir}" install
}
