# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@cinnarch.com>
# Based on gnome-screensaver package:
# Jan Alexander Steffens (heftig) <jan.steffens@gmail.com>
# Jan de Groot <jgc@archlinux.org>

pkgname=cinnamon-screensaver
pkgver=6.8.2
pkgrel=1.1
pkgdesc='Screensaver designed to integrate well with the Cinnamon desktop'
arch=(x86_64)
url='https://github.com/linuxmint/cinnamon-screensaver'
license=(GPL-2.0-or-later)
depends=(
  accountsservice
  bash
  cinnamon-desktop
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libgcc
  libx11
  libxext
  libxinerama
  libxrandr
  pam
  pango
  python
  python-cairo
  python-gobject
  python-setproctitle
  python-xapp
  xdotool
  xorg-xprop
)
optdepends=('cinnamon-translations: i18n')
makedepends=(
  git
  glib2-devel
  gobject-introspection
  meson
)
backup=(etc/pam.d/cinnamon-screensaver)
source=("git+https://github.com/linuxmint/cinnamon-screensaver.git#tag=$pkgver")
b2sums=('aa329718fcf97ad269929036e69d9bedb4809ba919e0ffc32feabf26fbfc93b2f6e4623ede140e3ab8a09e22b317dcfbc7f5700881792d814abd172e513e7c39')

build() {
  artix-meson $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
}
