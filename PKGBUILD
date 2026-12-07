# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=dovecot-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC dovecot init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/dovecot-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-world')
depends=('openrc' 'dovecot')
makedepends=('artix-appstream-generator')
provides=('init-dovecot')
conflicts=('init-dovecot')
backup=('etc/conf.d/dovecot')
source=("dovecot".{confd,initd})
sha256sums=('2aa928e26d529bc34dc430991b717f31621c688d79af6142a52257d33ea852ba'
            '75e12bdc57fff9dd2ace0f4cdb1a5f0c44621d4f6914af3424f49d0c813f0697')

package() {
    install -Dm755 "$srcdir/dovecot.initd" "$pkgdir/etc/init.d/dovecot"
    install -Dm644 "$srcdir/dovecot.confd" "$pkgdir/etc/conf.d/dovecot"

    artix-appstream-generator dovecot openrc "${pkgdir}/usr/share/metainfo"
}
