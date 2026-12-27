# Maintainer: George Rawlinson <grawlinson@archlinux.org>

pkgname=libresidfp
pkgver=1.3.1
pkgrel=1
pkgdesc='Cycle exact SID emulation'
arch=(x86_64)
url='https://github.com/libsidplayfp/libresidfp'
license=(GPL-2.0-only)
makedepends=(git)
provides=(libresidfp.so)
source=("$pkgname::git+$url#tag=v$pkgver")
sha512sums=('2da028652ddb735b12a794f0fa83f928b43e1cbd516d0815182b8dc6e818ee1f56d057d2026000362c5bd0049a51244456634cb3b0954dc2cf66613235170332')
b2sums=('cba0f8a72a7e4a309d11bf3af4bdaa8b3202468b9a88e44ff3bc812f69497adfb1a8b94d566f98de21e2fffa8e7fa70990852d4433d2dc6924f4bd2b7b051b50')

prepare() {
  cd "$pkgname"

  autoreconf -vfi
}

build() {
  cd "$pkgname"

  ./configure --prefix=/usr

  make
}

package() {
  depends+=(
    glibc
    libgcc libgcc_s.so
    libstdc++ libstdc++.so
  )

  cd "$pkgname"

  DESTDIR="$pkgdir" make install
}
