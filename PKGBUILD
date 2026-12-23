# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Christian Heusel <christian@heusel.eu>
# Contributor: Andrew Rabert <ar@nullsum.net>

pkgname=scrcpy
pkgver=5.2
pkgrel=1
pkgdesc='Display and control your Android device'
arch=(x86_64)
url='https://github.com/Genymobile/scrcpy'
license=(Apache-2.0)
depends=(android-tools ffmpeg glibc libusb sdl3)
makedepends=(git meson)
source=("git+$url#tag=v$pkgver"
        "$pkgname-server-$pkgver.apk::$url/releases/download/v$pkgver/$pkgname-server-v$pkgver")
b2sums=('26e729551548829d9ad608ccfb3975bc45da34bde1a6b35774525d4961579f4e38f000b2d974685e64d6c6b48d28cf42ec1bb6ed7b146483e352de1b2e94ceec'
        'ba839d55f526d431e1be3fc0066a172c998ac385499696f71ff47b2d1400e16fe54f430cd5807e83b394dfb154f6d6aec1315f77712af63bfd68c81b82e58fdf')

build() {
  mkdir -p build
  artix-meson build $pkgname \
    --buildtype release \
    -D b_lto=true \
    -D b_ndebug=true \
    -D prebuilt_server=../$pkgname-server-$pkgver.apk
  ninja -C build
}

package() {
  DESTDIR="$pkgdir" ninja -C build install
  install -Dm644 $pkgname/LICENSE -t "$pkgdir/usr/share/licenses/$pkgname"
}
