# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@cinnarch.com>
# Contributor: M0Rf30
# Contributor: unifiedlinux
# Contributor: CReimer

pkgname=cinnamon
pkgver=6.8.7
pkgrel=2
pkgdesc='Desktop environment which provides advanced innovative features and a traditional user experience'
arch=(x86_64)
url='https://github.com/linuxmint/cinnamon'
license=(GPL-2.0-or-later)
depends=(
  accountsservice
  at-spi2-core
  bash
  cairo
  cinnamon-control-center
  cinnamon-desktop
  cinnamon-menus
  cinnamon-screensaver
  cinnamon-session
  cinnamon-settings-daemon
  cinnamon-translations
  cjs
  dconf
  gcr
  gdk-pixbuf2
  glib2
  glibc
  gnome-backgrounds
  gnome-themes-extra
  gsound
  gstreamer
  gtk3
  gtk4
  gtk4-layer-shell
  hicolor-icon-theme
  libgcc
  libgirepository
  libglvnd
  libibus
  libical
  libkeybinder3
  libnm
  libnotify
  libsecret
  libx11
  libxcomposite
  libxext
  libxfixes
  muffin
  nemo
  network-manager-applet
  pam
  pango
  papirus-icon-theme
  polkit
  python
  python-cairo
  python-gobject
  python-pam
  python-pexpect
  python-pillow
  python-psutil
  python-requests
  python-setproctitle
  python-tinycss2
  python-xapp
  python-xkbcommon
  sound-theme-freedesktop
  timezonemap
  upower
  xapp
  xdg-desktop-portal-xapp
  xdotool
)
optdepends=(
  'blueman: Bluetooth support'
  'clockenstein: Default calendar event backend'
  'evolution-data-server: Alternative calendar event backend'
  'gnome-keyring: Secrets service backend'
  'ibus: input method support'
  'switcheroo-control: GPU offloading'
  'system-config-printer: printer settings'
  'touchegg: touch gestures'
  'wget: cover download support in audio applet'
)
makedepends=(
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  meson
  sassc
)
source=(
  "git+https://github.com/linuxmint/cinnamon.git#tag=$pkgver"
  cinnamon-set-wheel.patch
  30_org.archlinux.cinnamon.gschema.override
)
b2sums=(
  e8ee4b8bdf05cac74eba3e7f77b162ad070e4a1576a5a6c83fc6cff861c2c3f021d631cdbc95529bb221ed6d37db90de797a89f8f1f72b156da8f2d5176b7616
  3becf1f40068fc629109e6e7d464c3c484296afacc9ab6328b2ccbb3c9735bcbfa9550f9f73b430ede178ae668e37c660ce322b5b4d1873526de3d3d41185160
  c15c1303528432607ba1e8381cff3be0a902464b501059258bcd97fc1fb0f96d4d57aa4abe012302d9be2e70b3fa792167d3ff7dc62d4f2f7d4d3faef7ac050e
)

prepare() {
  cd $pkgname

  # Use wheel group instread of sudo (taken from Fedora)
  patch -Np1 -i ../cinnamon-set-wheel.patch

  # Cinnamon has no upstream backgrounds, use GNOME backgrounds instead
  # https://github.com/linuxmint/cinnamon/issues/3575#issuecomment-374887122
  sed -i 's|/usr/share/cinnamon-background-properties|/usr/share/gnome-background-properties|' \
    files/usr/share/cinnamon/cinnamon-settings/modules/cs_backgrounds.py

  # Don't hide any valid themes from the list
  sed -i '/if .* in THEMES_BLACKLIST:/,+1 d' files/usr/share/cinnamon/cinnamon-settings/modules/cs_themes.py
}

build() {
  artix-meson $pkgname build \
    --libexecdir=lib/$pkgname \
    -D docs=true
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
  install -Dm644 -t "$pkgdir/usr/share/glib-2.0/schemas" 30_org.archlinux.cinnamon.gschema.override
}
