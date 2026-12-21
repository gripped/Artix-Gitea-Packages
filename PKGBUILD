# Maintainer: Fabian Bornschein <fabiscafe@archlinux.org>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Ionut Biru <ibiru@archlinux.org>

pkgname=sushi
pkgver=51.3
pkgrel=1
pkgdesc="A quick previewer for Nautilus"
url="https://gitlab.gnome.org/GNOME/sushi"
arch=(x86_64)
license=(GPL-2.0-or-later)
depends=(
  cairo
  freetype2
  fribidi
  gjs
  glib2
  glibc
  glycin-gtk4
  gst-plugins-base-libs
  gstreamer
  gtk4
  harfbuzz
  hicolor-icon-theme
  libgcc
  libx11
  pango
  papers
)
makedepends=(
  blueprint-compiler
  git
  gobject-introspection
  meson
  webkitgtk-6.0
)
optdepends=(
  'libreoffice: OpenDocument formats'
  'webkitgtk-6.0: Render HTML files'
)
groups=(gnome)
# sushi tags use SSH signatures which makepkg doesn't understand
source=(
  "git+$url.git#tag=${pkgver/[a-z]/.&}"
)
b2sums=('17d2b00dc0a967d0be608871e6b3a62a1eea49f2a785051aa1b681f1d326a6aaf162c8495cd3952123ef5e5b34e0d37169c3b614a1a883bdc336c7acd1f17eb1')

prepare() {
  cd sushi
}

build() {
  artix-meson sushi build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --no-rebuild --destdir "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
