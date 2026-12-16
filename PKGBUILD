# Maintainer: Balló György <ballogyor+arch at gmail dot com>

pkgname=refine
pkgver=0.9.0
pkgrel=2
pkgdesc='Tweak various aspects of GNOME'
arch=(any)
url='https://tesk.page/refine/'
license=(GPL-3.0-or-later)
depends=(
  dconf
  glib2
  gtk4
  hicolor-icon-theme
  libadwaita
  libportal
  pango
  python
  python-gobject
)
makedepends=(
  appstream
  blueprint-compiler
  git
  meson
)
source=("git+https://gitlab.gnome.org/TheEvilSkeleton/Refine.git?signed#tag=$pkgver")
b2sums=(1b80ba15f015c6f02376448475ab072d143a424f3e77a00731530f287aa942f58217b43fc6dfbb1f6beacf71ea4aba46f38f102afe707faf34ac96258ef85f43)
validpgpkeys=(78EA2EFEF2F55C87D776F0BAFA9B0DB2217599CA) # TheEvilSkeleton <theevilskeleton@riseup.net>

prepare() {
  cd Refine

  # Mark the application as D-Bus activatable
  # https://gitlab.gnome.org/TheEvilSkeleton/Refine/-/merge_requests/67
  echo 'DBusActivatable=true' >> data/page.tesk.Refine.desktop.in.in
}

build() {
  artix-meson Refine build \
    -D exec_name_as_base_id=true
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --destdir "$pkgdir"

  python -m compileall -d /usr/share "$pkgdir/usr/share"
  python -O -m compileall -d /usr/share "$pkgdir/usr/share"
}
