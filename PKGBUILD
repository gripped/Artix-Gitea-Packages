# Maintainer: Fabian Bornschein <fabiscafe@archlinux.org>
# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>

pkgname=gnome-weather
pkgver=50.0
pkgrel=2
pkgdesc="Access current weather conditions and forecasts"
url="https://apps.gnome.org/Weather"
arch=(any)
license=(GPL-2.0-or-later)
depends=(
  dconf
  geoclue
  gjs
  gtk4
  hicolor-icon-theme
  libadwaita
  libgweather-4
)
makedepends=(
  appstream
  git
  gobject-introspection
  meson
  typescript
)
groups=(gnome)
source=(
  "git+https://gitlab.gnome.org/GNOME/gnome-weather.git#tag=${pkgver/[a-z]/.&}"
  "git+https://gitlab.gnome.org/BrainBlasted/gi-typescript-definitions.git"
  0001-Allow-to-configure-automatic-location-setting.patch
  0002-Various-fixes-for-the-search-provider.patch
  0003-Raise-existing-window-instead-of-opening-new-one-on-.patch
  gnome-weather-fix-build.patch
)
b2sums=('786c02a6afcd74ccf1e4220a4c0c54786e4aed7ea50a502d520199fad15173490100deee148b0da8fedb205e9950abff5446376ed2d7e68bb5541e923756e756'
        'SKIP'
        '8db41cc50f9832b9cf593fe18000d244ba1482366ce489de0dd0299dcf6bec7b661ae18eeb4e3413f8e31ea6cfebea60e29e0ea9042557e46de27523822d0a11'
        '7781cedc70dc1badfe3b12143f4483b86fef41271e7a8625bf6008c35815c02c70ceef74ee6f8277abaf70492b9713f8450fd34e629e8fe265d3af266e6f77d7'
        '1c607b5c65fb8dc935054a93986b37cd299a1e1c877a816404c43a7b4410f809ebc2bc276e38525e0e42fc7aadcc3aa0229da9ef5f0b97c66f379741d5f0d804'
        '455647e2cfcf30eab002948ee147740031d0e2f1ba830dfe1f644f910c41e845ed4005e159de6db235821b80e682f184e98a4e0bcd12216b28a12443c426ab5e')

prepare() {
  cd $pkgname

  # Allow to configure automatic location setting
  # https://gitlab.gnome.org/GNOME/gnome-weather/-/merge_requests/192
  git apply -3 ../0001-Allow-to-configure-automatic-location-setting.patch

  # Various fixes for the search provider
  # https://gitlab.gnome.org/GNOME/gnome-weather/-/merge_requests/193
  git apply -3 ../0002-Various-fixes-for-the-search-provider.patch

  # Raise existing window instead of opening new one on activation
  # https://gitlab.gnome.org/GNOME/gnome-weather/-/merge_requests/194
  git apply -3 ../0003-Raise-existing-window-instead-of-opening-new-one-on-.patch

  # Fix build with TypeScript 6.0
  # https://gitlab.gnome.org/GNOME/gnome-weather/-/merge_requests/227
  git apply -3 ../gnome-weather-fix-build.patch

  git submodule init
  git submodule set-url gi-types "$srcdir/gi-typescript-definitions"
  git -c protocol.file.allow=always -c protocol.allow=never submodule update
}

build() {
  artix-meson $pkgname build
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
