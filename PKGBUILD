# Maintainer: Fabian Bornschein <fabiscafe@archlinux.org>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>

pkgname=gnome-clocks
pkgver=51.0
pkgrel=3
pkgdesc="Clocks applications for GNOME"
url="https://apps.gnome.org/Clocks"
arch=(x86_64)
license=(GPL-2.0-or-later)
depends=(
  dconf
  geoclue
  geocode-glib-2
  glib2
  glibc
  gnome-desktop-4
  gsettings-desktop-schemas
  gtk4
  hicolor-icon-theme
  icu
  libadwaita
  libgcc
  libgweather-4
  libportal
)
makedepends=(
  git
  gobject-introspection
  meson
  vala
  vorbis-tools
  yelp-tools
)
groups=(gnome)
source=(
  "git+https://gitlab.gnome.org/GNOME/gnome-clocks.git?signed#tag=${pkgver/[a-z]/.&}"
  gnome-clocks-geolocation-lifecycle.patch
  gnome-clocks-geolocation-toggle.patch
  gnome-clocks-only-background-when-active.patch
  gnome-clocks-alarm-service.patch
  gnome-clocks-background-request.patch
)
b2sums=('7acee23d02fc4eb0c7a0d8a5be66facba03a1f1f2fc7730c1a6c021224e4a90f5e0c3df167d91356a711b705a150c5638be9c0dbbb1133e277b19534c07b1448'
        'bb9af4b4000d4f0ea7283312f7a9525eafd77c59e4f83a0b18cfc227bdf48ab9183317fd7f33bd35626fae2d97c564ae2d0bd16d7f24fc327315b46e8f162e94'
        '16a101e8d41f607068943f82bebce77bfdac7b5477e65ef3876dae1217d4203f25f8a5711490be061d7f7312ec19fc7cbc7f9bfae7b0fae683672afecaa58c6e'
        '5dfcd807a839eea408493539a16abc27774a6a7f7cb1d4065d1278001f82e4968e7d2960f7e8a6fe5b0599a2eb36e88c92c8801958689f7a58bc5d2258b26fb7'
        'ce3ed5ce592e4b69a13073b7070e0d013e57e34b9b138de88052b391a8c9dd4fc038bccd2dcc0ec02b3ac0a24fd46f1af605ca8f1ec5f95c7e074015c4bf4796'
        'd3e3a1b52902c87ec4075d3c8ce13d6c38c646cd536e9023acb8f75c634155dda416122c51c5fc0dd57a126255b5c38e3224d47417e56dda5d0b14a5df9b3ff3')
validpgpkeys=(
  3475CBA8D3483594C889B470D64A8D747F6FE706 # Maximiliano Sandoval <msandova@gnome.org>
)

prepare() {
  cd $pkgname

  # Use geolocation only when needed
  # https://gitlab.gnome.org/GNOME/gnome-clocks/-/merge_requests/338
  git apply -3 ../gnome-clocks-geolocation-lifecycle.patch

  # Add geolocation toggle to primary menu
  # https://gitlab.gnome.org/GNOME/gnome-clocks/-/merge_requests/339
  git apply -3 ../gnome-clocks-geolocation-toggle.patch

  # Don't run in the background when inactive
  # https://gitlab.gnome.org/GNOME/gnome-clocks/-/merge_requests/376
  git apply -3 ../gnome-clocks-only-background-when-active.patch

  # Move alarm handling out of the window
  # https://gitlab.gnome.org/GNOME/gnome-clocks/-/merge_requests/432
  git apply -3 ../gnome-clocks-alarm-service.patch

  # Request background access through the portal
  # https://gitlab.gnome.org/GNOME/gnome-clocks/-/merge_requests/433
  git apply -3 ../gnome-clocks-background-request.patch

}

build() {
  artix-meson $pkgname build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --no-rebuild --destdir "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
