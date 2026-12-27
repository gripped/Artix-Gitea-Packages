# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Gaetan Bisson <bisson@archlinux.org>
# Contributor: Simon Perry <aur [at] sanxion [dot] net>
# Contributor: Jonas Nyrén <jonas.nyren*mindkiller.com>

pkgname=libsidplayfp
pkgver=3.3.0
pkgrel=1
pkgdesc='Library to play Commodore 64 music'
arch=(x86_64)
url='https://github.com/libsidplayfp/libsidplayfp'
license=(GPL-2.0-only)
makedepends=(
  git
  vice
  xa
  libusb
  libresidfp
  libexsid
  libgcrypt
)
optdepends=(
  'vice: better SID support'
  'libusb: USBSID support'
)
provides=(
  libsidplayfp.so
  libstilview.so
)
source=(
  "$pkgname::git+$url#tag=v$pkgver"
  'github.com-libsidplayfp-exsid-driver::git+https://github.com/libsidplayfp/exsid-driver'
  'github.com-LouDnl-USBSID-Pico-driver::git+https://github.com/LouDnl/USBSID-Pico-driver'
)
sha512sums=('66190598c8ac5af371e6ead9a6adc8cae0933bdae1ad1f438e51ea03b0599aee459f11c82f0cf893334105d477a6e72e395108d5864df9150d459aea5bdc7b52'
            'SKIP'
            'SKIP')
b2sums=('31103d6b6a4a471aac818396db0954859046f1f2e76524b06a32513bc3d0e3d5351ad499392383df5e3766ef0966657d1521143cc567a5a515f6e46e969ccd8b'
        'SKIP'
        'SKIP')

prepare() {
  cd "$pkgname"

  # prepare git submodule(s)
  git submodule init
  git config submodule.src/builders/exsid-builder/driver.url "$srcdir/github.com-libsidplayfp-exsid-driver"
  git config submodule.src/builders/usbsid-builder/driver.url "$srcdir/github.com-LouDnl-USBSID-Pico-driver"
  git -c protocol.file.allow=always submodule update
}

build() {
  cd "$pkgname"

  autoreconf -vfi

  ./configure \
    --prefix=/usr \
    --with-exsid \
    --with-usbsid

  sed -i -e 's/ -shared / -Wl,-O1,--as-needed\0/g' libtool

  make
}

package() {
  depends+=(
    glibc
    libgcc libgcc_s.so
    libstdc++ libstdc++.so
    libresidfp libresidfp.so
    libexsid libexsid.so
  )
  DESTDIR="$pkgdir" make -C "$pkgname" install
}
