# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@cinnarch.com>
# Based on gnome-control-center:
# Jan Alexander Steffens (heftig) <jan.steffens@gmail.com>
# Jan de Groot <jgc@archlinux.org>

pkgname=cinnamon-control-center
pkgver=6.8.1
pkgrel=1
pkgdesc='A collection of configuration plugins used in cinnamon-settings'
arch=(x86_64)
url='https://github.com/linuxmint/cinnamon-control-center'
license=(GPL-2.0-or-later)
depends=(
  at-spi2-core
  cairo
  cinnamon-desktop
  cinnamon-settings-daemon
  colord
  dconf
  gdk-pixbuf2
  glib2
  glibc
  gnome-color-manager
  gtk3
  hicolor-icon-theme
  libgcc
  libcolord
  libgudev
  libmm-glib
  libnm
  libnma
  libwacom
  libx11
  libxi
  nm-connection-editor
  pango
  polkit
  upower
)
optdepends=('cinnamon-translations: i18n')
makedepends=(
  cinnamon-menus
  git
  glib2-devel
  meson
)
options=(!emptydirs)
source=("git+https://github.com/linuxmint/cinnamon-control-center.git#tag=$pkgver")
b2sums=('7d2dddf93e3f34dd0643ec37093d55202611f834a665ad124a95c13e6387356a852345f8dff53b64625b64b42aecd7c0ad692e894889322ae7916600d5124c74')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"

  # /usr/bin/cinnamon-control-center is not meant for users, it is a development troubleshooting tool.
  # Just install the shell libs/headers.
  # https://github.com/linuxmint/Cinnamon/pull/7382#issuecomment-374894901
  rm "$pkgdir"/usr/bin/cinnamon-control-center
  rm "$pkgdir"/usr/share/cinnamon-control-center/ui/shell.ui
}
