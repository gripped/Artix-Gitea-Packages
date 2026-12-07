# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=thermald-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC thermald init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/thermald-openrc'
license=('GPL-2.0-or-later')
depends=('dbus-openrc' 'thermald')
makedepends=('artix-appstream-generator')
provides=('init-thermald')
conflicts=('init-thermald')
source=("thermald.initd")
sha256sums=('c53e318a6da1e3abd758f864e870f3186ebfe49c729fe65b0f2dd94168e65892')

package() {
    install -Dm 755 "$srcdir/thermald.initd" "$pkgdir/etc/init.d/thermald"

    artix-appstream-generator thermald openrc "${pkgdir}/usr/share/metainfo"
}
