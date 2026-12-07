# Maintainer: Rafli Akmal <rafliakmaltejakusuma@gmail.com>
# Contributor: artoo <artoo@artixlinux.org>
# Contributor: Oscar Campos <damnwidget@artixlinux.org>

pkgname=tlp-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC tlp init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/tlp-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'tlp')
makedepends=('artix-appstream-generator')
provides=('init-tlp')
conflicts=('init-tlp')
source=('tlp.initd')
sha256sums=('4fc771f1ce9423b1f5facc006845d3ab5cbce3bfdf1aa0737b2ed8e7d6f8c3ac')

package() {
    install -Dm755 "$srcdir/tlp.initd" "$pkgdir/etc/init.d/tlp"

    artix-appstream-generator tlp openrc "${pkgdir}/usr/share/metainfo"
}
