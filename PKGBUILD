# Maintainer: Gaetan Bisson <bisson@archlinux.org>
# Contributor: Miguel Revilla <yo@miguelrevilla.com>
# Contributor: Massimiliano Torromeo <massimiliano.torromeo@gmail.com>
# Contributor: goodmen <goodmenzy@gmail.com>

pkgname=openipmi
_pkgname=OpenIPMI
pkgver=2.0.39
pkgrel=1
pkgdesc='Full-function IPMI (Intelligent Platform Management Interface) system'
url='http://openipmi.sourceforge.net/'
arch=('x86_64')
license=('BSD-3-Clause' 'GPL-2.0-or-later' 'LGPL-2.0-or-later' 'LGPL-2.1-or-later')
makedepends=('python' 'swig')
depends=('popt' 'ncurses' 'net-snmp' 'glib2' 'gdbm' 'libedit')
optdepends=('python: bindings')
source=("https://downloads.sourceforge.net/project/${pkgname}/${_pkgname}%202.0%20Library/${_pkgname}-${pkgver}.tar.gz"
         swig-4.5.patch)
sha512sums=('0ccb4ed2c81bce9e771191ab065b3b9ac05985e46a73603ab9713f4e619b665421a07614081220d0e8f21c308eb4e7b74244240621bf2238b858594a2e8d26e1'
            'a2df73f76a26edbe2c5ef6a414154de3dd74b0623e84190c23b4cfae6ef0e104af47491774b4276e22cf673a2d225dfda4834eefa582a97b92bff9b68b99c9df')

prepare() {
	cd "${srcdir}/${_pkgname}-${pkgver}"
	# SWIG 4.5 no longer supplies aliases for the Python 2 C API.
	patch -p1 -i ../swig-4.5.patch
	# Upstream dropped ChangeLog in 2.0.38, but automake still runs in GNU mode.
	touch ChangeLog
	autoreconf -fiv
}

build() {
	cd "${srcdir}/${_pkgname}-${pkgver}"
	PYTHONWARNINGS=ignore ./configure \
		--prefix=/usr \
		--sysconfdir=/etc \

	make
}

package() {
	cd "${srcdir}/${_pkgname}-${pkgver}"
	make DESTDIR="${pkgdir}" install-exec
	make DESTDIR="${pkgdir}" install
	install -Dm644 doc/IPMI.pdf "${pkgdir}/usr/share/doc/${pkgname}/IPMI.pdf"
	install -Dm644 COPYING.BSD -t "${pkgdir}/usr/share/licenses/${pkgname}/"
}
