# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Maintainer: Jelle van der Waa <jelle@archlinux.org>
# Contributor: Balló György <ballogyor+arch at gmail dot com>
# Contributor: Fabian Bornschein <fabiscafe@archlinux.org>
# Contributor: Stefano Facchini <stefano.facchini@gmail.com>

pkgname=gnome-boxes
pkgver=50.1
pkgrel=2
pkgdesc='Simple GNOME application to access virtual systems'
arch=(x86_64)
url='https://apps.gnome.org/Boxes/'
license=(LGPL-2.0-or-later)
depends=(
  cairo
  cdrtools
  dconf
  edk2-ovmf
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libarchive
  libgcc
  libgudev
  libhandy
  libosinfo
  libportal
  libportal-gtk3
  libsoup3
  libusb
  libvirt-glib
  libxml2
  qemu-desktop
  spice-gtk
  webkit2gtk-4.1
)
makedepends=(
  appstream
  git
  gobject-introspection
  itstool
  meson
  vala
)
groups=(gnome-extra)
source=(
  # GNOME Boxes tags use SSH signatures which makepkg doesn't understand
  "git+https://gitlab.gnome.org/GNOME/gnome-boxes.git#tag=${pkgver/[a-z]/.&}"
  "git+https://gitlab.gnome.org/felipeborges/libovf-glib.git"
  gnome-boxes-new-wm.patch
  0001-Use-fallback-dirs-when-user-special-dirs-don-t-exist.patch
  0002-Use-GApplication-to-parse-command-line-options.patch
  0003-Present-existing-window-on-activation.patch
  0004-Revert-spice-display-Only-downscale-displays.patch
  0005-spice-display-Set-zoom-level-based-on-scale-factor.patch
  gnome-boxes-fix-smooth-scrolling.patch
)
b2sums=('86e668c384bf3f788efc73b56a5883b5d7128a24699ded2d448bc6dae7008e18179668239ae0d2e3d9d4e91de22a7a9cb4cb1b4fe31886e8acb9bd659881a848'
        'SKIP'
        '7a9eead50785aeea37ca91b1a36cab39ebdd26ef1ac0909e4e6eb1bf86328bba161983c93d3cfa70fde2af2639ad8fb1d7dbe77950660edc0c740de21f9051b7'
        '47eed5be1a5e051de69d53db5d00a0f063322ca96b1d9b7a3d4d2c62a07ce1f0a0cce68cee5ce0b5e18a8fb71a9b910c701c0349399435bb9644c9548cbf6128'
        '5d77bb4665464910af3f3049864ed21829c0b919914bafa2a06cb1e2f4145b3d9fb368b85fc6493812cef1056513b09cd04fe48559a30841cb57e91cab8abf26'
        '0a0426251c68a27d023bebc7aa40dc40275446a5159dce28517c88eec4a3ff6a02c10e8b54157b524df5547ddf19145bd21150eacbca85992f569616d1180438'
        '1ae2e4e1826d9f7fd6da2bb4a2066a33b9bc90a128bdfb69ab2ab3027917802049e212ecd5be886ccc497adce149bc127d5d2d2097db6ef6ec71d8cc83b7c58b'
        'cfb955eab3aba05bc8ccdee7ee56ec2f0b1a0a9879fc8181fcc38f5d33c6bed7ffd1bb7385ef2565a0ad6efe340ffd6f65a53ff66b52164a2ab10b66d9151682'
        '7bf44d202b0fc76e90a9d004ad23c4374a299e31a1333030d6d3a3bdcf04f455e6fd049de43c6518a00eaf972543d261d73a3359821a012a7820f960f58bb525')

prepare() {
  cd $pkgname

  git submodule init
  git submodule set-url subprojects/libovf-glib "$srcdir/libovf-glib"
  git -c protocol.file.allow=always -c protocol.allow=never submodule update

  # Fix Ctrl+N shortcut not working
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/614
  git apply -3 ../gnome-boxes-new-wm.patch

  # Use fallback dirs when user special dirs don't exist
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/634
  git apply -3 ../0001-Use-fallback-dirs-when-user-special-dirs-don-t-exist.patch

  # Use GApplication to parse command line options
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/677
  git apply -3 ../0002-Use-GApplication-to-parse-command-line-options.patch

  # Present existing window on activation
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/678
  git apply -3 ../0003-Present-existing-window-on-activation.patch

  # Set zoom level based on scale factor
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/684
  git apply -3 ../0004-Revert-spice-display-Only-downscale-displays.patch
  git apply -3 ../0005-spice-display-Set-zoom-level-based-on-scale-factor.patch

  # Fix scrolling after reopening a VM
  # https://gitlab.gnome.org/GNOME/gnome-boxes/-/merge_requests/718
  git apply -3 ../gnome-boxes-fix-smooth-scrolling.patch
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
