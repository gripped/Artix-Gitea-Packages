# Maintainer Nathan Owens <ndowens@artixlinux.org>

pkgname=prosody-openrc
pkgver=20261207
pkgrel=1
pkgdesc="OpenRC prosody init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/prosody-openrc'
license=('GPL-2.0-or-later')
depends=('openrc' 'prosody')
makedepends=('artix-appstream-generator')
provides=('init-prosody')
conflicts=('init-prosody')
source=("prosody.initd")
sha256sums=('cf15eb2852b2f6cd75794a7444df49c75fb1cb99afa19e0fe35d60a7a648e4ca')

package() {
  install -Dm755 "$srcdir/prosody.initd" "$pkgdir/etc/init.d/prosody"

  artix-appstream-generator prosody openrc "${pkgdir}/usr/share/metainfo"
}
