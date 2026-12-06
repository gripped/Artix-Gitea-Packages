# Maintainer: Caleb Maclennan <caleb@alerque.com>
# Contributor: Aaron Blasko <blaskoazzolaaaron [at] gmail.com>

pkgname=hyprlock
pkgver=0.9.7
pkgrel=5
pkgdesc='hyprland’s GPU-accelerated screen locking utility'
arch=(x86_64 aarch64)
url="https://github.com/hyprwm/$pkgname"
license=(BSD-3-Clause)
depends=(cairo # libcairo.so
         libgcc # libgcc_s.so
         'libstdc++' # libstdc++.so
         glibc # libc.so libm.so
         hyprgraphics # libhyprgraphics.so
         hyprlang # libhyprlang.so
         hyprutils # libhyprutils.so
         libdrm # libdrm.so
         libglvnd # libEGL.so
         libxkbcommon # libxkbcommon.so
         mesa # libgbm.so
         pam # libpam.so
         pango # libpango-1.0.so libpangocairo-1.0.so
         sdbus-cpp # libsdbus-c++.so
         wayland # libwayland-client.so libwayland-egl.so
         wayland-protocols)
makedepends=(cmake
             hyprwayland-scanner
             patchutils)
backup=("etc/pam.d/$pkgname")
_archive="$pkgname-$pkgver"
source=("$url/archive/v$pkgver/$_archive.tar.gz"
        "$url/commit/1c8367b0.patch")
sha256sums=('01145790570ffabd31e9b528c517bdccae76f36e72d733f00c2696d9c3bf2c88'
            'b022346a92833e914991fed659651ba8b4314bbbad0440de3ea27caa7a3fbefd')

prepare() {
	cd "$_archive"
	# https://github.com/hyprwm/hyprlock/issues/1113
	filterdiff -x '*/flake.lock' ../1c8367b0.patch | patch -p1
}

build() {
	cd "$_archive"
	cmake -B build \
		-D CMAKE_INSTALL_PREFIX=/usr \
		-D CMAKE_BUILD_TYPE=Release
	cmake --build build
}

package() {
	depends+=(libhyprgraphics.so
	          libhyprlang.so
	          libhyprutils.so
	          libEGL.so
	          libxkbcommon.so
	          libpam.so
	          libsdbus-c++.so
	          libwayland-client.so libwayland-egl.so)
	cd "$_archive"
	DESTDIR="$pkgdir" cmake --install build
	install -Dm0644 -t "$pkgdir/usr/share/licenses/$pkgname/" LICENSE
}
