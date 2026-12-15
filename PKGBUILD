# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: David Runge <dvzrv@archlinux.org>
# Contributor: Gaetan Bisson <bisson@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>

pkgname=libmpdclient
pkgver=2.28
pkgrel=1
pkgdesc="C library to implement a MPD client"
arch=(x86_64)
url="https://www.musicpd.org/libs/libmpdclient/"
license=(BSD-2-Clause BSD-3-Clause)
depends=(glibc)
makedepends=(git meson)
provides=(libmpdclient.so)
source=(git+https://github.com/MusicPlayerDaemon/libmpdclient.git?signed#tag=v${pkgver})
sha512sums=('dbe25fdc82101f6b87a86f600f828aff2ad565d9f082d4603c7d06785673a38b38100f708e703be6d67c2f13563667145a4a57ae709e4eb21d7dc59a8f4a31b5')
b2sums=('5ebeed461a291b7050677b5192141afc8b1ec8f75a49a730eb056f2a7e6f6aecf238d0e9e972bc4631aaef3a52dd0dc7906c15f41fd25c5064474383adb0cd38')
validpgpkeys=('0392335A78083894A4301C43236E8A58C6DB4512') # Max Kellermann <max@blarg.de>

build() {
  artix-meson build $pkgname
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
  install -vdm 755 "$pkgdir/usr/share/licenses/$pkgname"
  ln -sv /usr/share/doc/$pkgname/BSD-2-Clause.txt "$pkgdir/usr/share/licenses/$pkgname/"
  ln -sv /usr/share/doc/$pkgname/BSD-3-Clause.txt "$pkgdir/usr/share/licenses/$pkgname/"
}
