# Maintainer: Fabian Bornschein <fabiscafe@archlinux.org>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>

pkgname=gnome-text-editor
pkgver=51.0
pkgrel=2
pkgdesc="A simple text editor for the GNOME desktop"
url="https://apps.gnome.org/TextEditor/"
arch=(x86_64)
license=(GPL-3.0-or-later)
depends=(
  dconf
  editorconfig-core-c
  glib2
  glibc
  gtk4
  gtksourceview5
  hicolor-icon-theme
  libadwaita
  libgcc
  libspelling
  pango
)
makedepends=(
  appstream
  git
  glib2-devel
  meson
  yelp-tools
)
groups=(gnome)
source=(
  "git+https://gitlab.gnome.org/GNOME/gnome-text-editor.git#tag=${pkgver/[a-z]/.&}"
  0001-search-refocus-entry.patch
)
b2sums=('162f610d07385f0b1e0470f1489aad96f370061087a784001786aea95dc3b58560da4cdd051f69bb130f64e7a5f3c8be4c99e898e64c82bd3917a14ccbff4b6a'
        '99bf0ef503b7e1a7f26659a3566580f967d530df0dd8b7036d9a62eb337eaad620ae95c1caed04cfeb02ea7af919911579cfabc441f3c106ebdae5de8c57ad59')

prepare() {
  cd $pkgname

  # Refocus search entry
  # https://gitlab.gnome.org/GNOME/gnome-text-editor/-/merge_requests/263
  git apply -3 ../0001-search-refocus-entry.patch
}

build() {
  local meson_options=(
    -D bugreport_url="https://gitlab.archlinux.org/archlinux/packaging/packages/gnome-text-editor/-/issues"
  )

  artix-meson $pkgname build "${meson_options[@]}"
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --no-rebuild --destdir "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
