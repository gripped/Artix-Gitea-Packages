# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: George Hu <integral@archlinux.org>
# Contributor: Maxime Gauduin <alucryd@archlinux.org>
# Contributor: Tofe <chris.chapuis@gmail.com>
# Contributor: zhuqin <zhuqin83@gmail.com>
# Contributor: tri1976 <trile7@gmail.com>
# Contributor: snoopy33 <snoopy33@no-log.org>

pkgname=cairo-dock-plug-ins
pkgver=3.7.0
pkgrel=1
pkgdesc="Plugins for Cairo-Dock"
arch=('x86_64')
url="https://github.com/Cairo-Dock/${pkgname}"
license=('GPL-3.0-or-later')
depends=(
	'cairo-dock'
	'python'
	'python-gobject'
	'ruby'
	'cairo'
	'pango'
	'librsvg'
	'libxml2'
	'glib2'
	'gtk3'
	'gdk-pixbuf2'
	'alsa-lib'
	'libetpan'
	'gnome-menus'
	'gvfs'
	'libxklavier'
	'libxrandr'
	'libx11'
	'libxxf86vm'
	'upower'
	'zeitgeist'
	'libexif'
	'vte3'
	'lm_sensors'
	'curl'
	'wget'
	'libdbusmenu-glib'
	'libdbusmenu-gtk3'
	'libayatana-indicator'
	'ayatana-ido'
	'libical'
	'libpulse'
	'fftw'
	'json-c'
)
makedepends=('cmake' 'git' 'vala')
replaces=('cairo-dock-plugins')
source=("git+${url}.git#tag=${pkgver}")
sha256sums=('35684794703579f2c668a96d5bb848ab28594005781c72b532418cea22b1e1fd')

build() {
	cmake -B build \
		-S "${pkgname}" \
		-D CMAKE_BUILD_TYPE=None \
		-D CMAKE_PREFIX_PATH=/usr \
		-D WITH_VALA_SRC=yes

	cmake --build build
}

package() {
	DESTDIR="${pkgdir}" cmake --install build
}
