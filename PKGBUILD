# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Caleb Maclennan <caleb@alerque.com>
# Contributor: Daniel Eklöf <daniel at ekloef dot se>

pkgname=fuzzel
pkgver=1.15.1
pkgrel=1
pkgdesc='Application launcher for wlroots based Wayland compositors'
url="https://codeberg.org/dnkl/$pkgname"
arch=(x86_64)
license=(MIT)
depends=(cairo
         fcft
         fontconfig
         libfcft.so
         libpng
         libxkbcommon
         pixman
         wayland
         resvg) # resvg is preferred by upstream
makedepends=(meson
             scdoc
             tllist
             wayland-protocols)
backup=('etc/xdg/fuzzel/fuzzel.ini')
source=("$url/releases/download/$pkgver/fuzzel-$pkgver.tar.gz"{,.sig})
sha256sums=('4e2099d53c9944f0eb2565d61caee028fac4e2e79c049a822d4e2cd67998e912'
            'SKIP')
validpgpkeys=('B19964FBBA09664CC81027ED5BBD4992C116573F') # Daniel Eklöf (Git signing) <daniel@ekloef.se>

build() {
	cd "$pkgname-$pkgver"
	# Between meson-1.10.1 and 1.11.2 the header finder stopped finding resvg.h in
	# the place it has always been which made this package unreproducible (even
	# accounting for the checksum change that happened at the same time thanks to
	# Codeberg's gzip backend change).
	CFLAGS+=' -I/usr/include/resvg'
	artix-meson \
		-Denable-cairo=enabled \
		-Dpng-backend=libpng \
		-Dsvg-backend=resvg \
		. build
	meson compile -C build
}

package() {
	cd "$pkgname-$pkgver"
	meson install -C build --destdir "$pkgdir"
	install -Dm0644 -t "$pkgdir/usr/share/licenses/$pkgname/" LICENSE
}
