# Maintainer: Nathan Owens <ndowens @ artixlinux.org>
# Contributor: capezotte <capezotte @ artixlinux.org>

pkgname=stubby-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC Stubby init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/stubby-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'stubby')
makedepends=('artix-appstream-generator')
provides=('init-stubby')
conflicts=('init-stubby')
backup=('etc/conf.d/stubby')
source=("stubby.confd"
        "stubby.initd"
        "stubby.logrotate")
sha256sums=('d9777a6f3092115566a9c786f929c0d2b3c3a92d2fa78d37e44962acb1133480'
            '29bf06129d1c421743f9de07b4c2ddaa5415c987d38395b69b644aa4e6ef0dbf'
            '73140697520a1ccdf2096cb2044aacc32ad1c5238973a93d781755c9c8bb6a0d')

package() {
	install -Dm755 "$srcdir/stubby.initd" "$pkgdir/etc/init.d/stubby"
	install -Dm644 "$srcdir/stubby.confd" "$pkgdir/etc/conf.d/stubby"
	install -Dm644 "$srcdir/stubby.logrotate" "$pkgdir/etc/logrotate.d/stubby"

	artix-appstream-generator stubby openrc "${pkgdir}/usr/share/metainfo"
}
