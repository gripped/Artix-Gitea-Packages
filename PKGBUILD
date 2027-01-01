# Maintainer: David Runge <dvzrv@archlinux.org>
# Contributor: Gaetan Bisson <bisson@archlinux.org>
# Contributor: Angel Velasquez <angvp@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>
# Contributor: Alexander Fehr <pizzapunk gmail com>
# Contributor: Link Dupont <link@subpop.net>

pkgname=mpc
pkgver=0.36
pkgrel=1
pkgdesc="Minimalist command line interface to MPD"
arch=(x86_64)
url="https://www.musicpd.org/clients/mpc/"
license=(GPL-2.0-or-later)
depends=(glibc)
makedepends=(
  libmpdclient
  meson
  python-sphinx
  rsync
)
source=(https://www.musicpd.org/download/$pkgname/${pkgver%.*}/$pkgname-$pkgver.tar.xz{,.sig})
sha512sums=('1af77ab96c25e7f69afee544d4525d827faf6c67eb893132e0e1875dba999d34b8a5dfbb68efe29a8922ac83061aaaccf84bdd6da07ef3498e2965df0fb1580f'
            'SKIP')
b2sums=('18335d1b13d0ed934ca75d97b4824ca8d1e8722f229b349540a1103761c215921f4574b2e9cc6692df5bbfd92b526631a281490706a1a130312c325a9052b62f'
        'SKIP')
validpgpkeys=('0392335A78083894A4301C43236E8A58C6DB4512') # Max Kellermann <max@blarg.de>


build() {
  artix-meson build $pkgname-$pkgver
  meson compile -C build
}

package() {
  depends+=(
    libmpdclient libmpdclient.so
  )

  meson install -C build --destdir "$pkgdir"
  install -vDm 644 $pkgname-$pkgver/contrib/mpc-completion.bash "$pkgdir/usr/share/bash-completion/completions/mpc"
  # the html documentation is not reproducible and only the man page is needed
  rm -rvf "$pkgdir/usr/share/doc/$pkgname/"{html,contrib/*.bash}
}
