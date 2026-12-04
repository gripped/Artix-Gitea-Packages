# Maintainer: artoo <artoo@artixlinux.org>

pkgname=krb5-openrc
pkgver=20261204
pkgrel=1
pkgdesc="OpenRC krb5 init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/krb5-openrc"
license=('GPL-2.0-or-later')
groups=('openrc-system')
provides=('init-krb5')
depends=('openrc' 'krb5')
makedepends=('artix-appstream-generator')
conflicts=('init-krb5')
source=("krb5kadmind.initd"
        "krb5kdc.initd"
        "krb5kpropd.initd")
sha256sums=('0fbe7d615394477503de5801a2b225c5ccbae255aef601a17b91a7c262648864'
            '09f9599c63100d47e00f2fa76f21f5c1031b1b2358aaa51251599be9eb1fa9cc'
            '3d30d8c1d5d1e4b4dd254ef7699315ca5b0cb542f0434c33d9b1b6a50b950a85')

package() {
    for f in krb5kadmind krb5kdc krb5kpropd;do
        install -Dm755 "${srcdir}/$f".initd "${pkgdir}"/etc/init.d/"$f"
    done

    artix-appstream-generator krb5 openrc "${pkgdir}/usr/share/metainfo"
}
