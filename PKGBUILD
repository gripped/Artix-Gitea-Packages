# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Christian Heusel <christian@heusel.eu>
# Contributor: Andrew Rabert <ar@nullsum.net>

pkgname=scrcpy
pkgver=5.1
pkgrel=1
pkgdesc='Display and control your Android device'
arch=(x86_64)
url='https://github.com/Genymobile/scrcpy'
license=(Apache-2.0)
depends=(android-tools ffmpeg glibc libusb sdl3)
makedepends=(git meson)
source=("git+$url#tag=v$pkgver"
        "$pkgname-server-$pkgver.apk::$url/releases/download/v$pkgver/$pkgname-server-v$pkgver")
b2sums=('a1570f0e711951365175fa7eb2c426e4a8c4057aa2ee3c93a513bad26db36b0431c527f3064e8219cde87dd2907d997f9169fa9c5ecd10e63d4fb22b86164fa6'
        '0a35bf78740c05f8f29e836dfd5e7914f5d3d0c0b327cc8748ef132d5ea6f08cb8eaf266d944f86ad24204642efb796d457056bfc9ff2c3a0de5ead5b592ad15')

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
