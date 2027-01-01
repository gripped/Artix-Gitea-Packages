# Maintainer:
# Contributor: Mark Wagie

pkgname=xdg-desktop-portal-xapp
pkgver=1.2.4
pkgrel=1
pkgdesc='A backend implementation for xdg-desktop-portal using GTK and various pieces of Cinnamon/MATE/Xfce4 infrastructure'
arch=(x86_64)
url='https://github.com/linuxmint/xdg-desktop-portal-xapp'
license=(LGPL-2.1-or-later)
depends=(
  cairo
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  libgcc
  xapp
  xapp-symbolic-icons
  xdg-desktop-portal
  xdg-desktop-portal-gtk
)
makedepends=(
  git
  glib2-devel
  meson
)
provides=(xdg-desktop-portal-impl)
source=("git+https://github.com/linuxmint/xdg-desktop-portal-xapp.git#tag=$pkgver")
b2sums=('cae2deb53647e814ff902cf229599d1b5004107e2158690a8d7a739140dcadb8680e8dc36fda3510495a7873dc774c8c2a94bb75416b4b919817edff66a0cf72')

build() {
  artix-meson -D systemduserunitdir=/usr/lib/systemd $pkgname build
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
}
