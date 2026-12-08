# Maintainer: Fabian Bornschein <fabiscafe@archlinux.org>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>

pkgname=gnome-calendar
pkgver=51.0
pkgrel=2
pkgdesc="Simple and beautiful calendar application designed to perfectly fit the GNOME desktop"
url="https://apps.gnome.org/Calendar"
arch=(x86_64)
license=(GPL-3.0-or-later)
depends=(
  dconf
  evolution-data-server
  fribidi
  geoclue
  geocode-glib
  glib2
  glibc
  graphene
  gsettings-desktop-schemas
  gtk4
  hicolor-icon-theme
  libadwaita
  libedataserverui4
  libgcc
  libgweather-4
  libical
  libsoup3
  pango
)
makedepends=(
  blueprint-compiler
  git
  glib2-devel
  meson
)
optdepends=(
  'gnome-control-center: Manage online accounts'
  'xdg-desktop-portal-impl: Various user settings (e.g. 24-hour clock)'
)
groups=(gnome)
source=(
  "git+https://gitlab.gnome.org/GNOME/gnome-calendar.git#tag=${pkgver/[a-z]/.&}"
  gnome-calendar-timeline-search.patch
  gnome-calendar-search-provider.patch
  gnome-calendar-weather-location.patch
  0001-Support-libical-4.0.0.patch
)
b2sums=('f7aae64783502777e1ee8e796981dc7446e81c3ee14e7b1ae9eba0b4d830d434bfae4b1425faca883fd48362f21b4cb3addf8e3fa86806900c3289c0cab3aed0'
        '3f8a1617f6641d87d9e5c7b5b148e829fa0a789df8768fa86e3399b73795b3bd2798ee43de8ad32c5cfb9b700f72929810bd59f9403d0d7886cb47cb0f87a509'
        '288773be34c78a3a6623b320bfde18558b58767c3989d5024900465774a021e45c5adfb4ed552d9451f1209e2ca2a8d0efcaa12e7094ece219bc290a546497e4'
        '2bf22cba271d0d32c110611483cf31a91b87a7509706aeca240418867d729a2f3a927ebd9ea7dec7a6e85d18ea6594690fb7d4e305e6253ba35b14c1292dffaa'
        '475f289d527efaf68a6a5df4e5205ad85fe355f38b85a4e9abb4bd8fe16d15aaae6f3ec217f3e6e99d7c0bd6bd7c37c62a39998907422e843b9686c9fb9c86b0')

prepare() {
  cd $pkgname

  # Fix timeline search completion
  # https://gitlab.gnome.org/GNOME/gnome-calendar/-/merge_requests/521
  git apply -3 ../gnome-calendar-timeline-search.patch

  # Check if event exists before loading it
  # https://gitlab.gnome.org/GNOME/gnome-calendar/-/merge_requests/522
  git apply -3 ../gnome-calendar-search-provider.patch

  # Restore manual location selection
  # https://gitlab.gnome.org/GNOME/gnome-calendar/-/merge_requests/523
  git apply -3 ../gnome-calendar-weather-location.patch

  # Fix build with libical 4.0
  # https://gitlab.gnome.org/GNOME/gnome-calendar/-/merge_requests/763
  git apply -3 ../0001-Support-libical-4.0.0.patch
}

build() {
  artix-meson $pkgname build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs ||:
}

package() {
  meson install -C build --no-rebuild --destdir "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
