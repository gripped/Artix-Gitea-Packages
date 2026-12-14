# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@cinnarch.com>
# Contributor: Ner0

pkgname=nemo
pkgver=6.8.6
pkgrel=1
pkgdesc='File manager for Cinnamon (Nautilus fork)'
arch=(x86_64)
url='https://github.com/linuxmint/nemo'
license=('GPL-3.0-or-later AND LGPL-2.1-or-later')
depends=(
  at-spi2-core
  bash
  cairo
  cinnamon-desktop
  dconf
  exempi
  gdk-pixbuf2
  glib2
  glibc
  gst-plugins-base-libs
  gstreamer
  gtk-layer-shell
  gtk3
  gvfs
  hicolor-icon-theme
  json-glib
  libexif
  libgcc
  libx11
  libxmlb
  pango
  python
  python-cairo
  python-gobject
  wayland
  xapp
)
optdepends=(
  'catdoc: search helpers support for legacy MS Word files'
  'cinnamon-translations: i18n'
  'ffmpegthumbnailer: support for video thumbnails'
  'ghostscript: search helpers support for PostScript files'
  'libgsf: search helpers support for MS Office files'
  'libreoffice: search helpers support for legacy MS PowerPoint files'
  'poppler: search helpers support for PDF files'
  'python-xlrd: search helpers support for legacy MS Excel files'
)
makedepends=(
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  intltool json-glib
  libgsf
  meson
)
source=(
  "git+https://github.com/linuxmint/nemo.git#tag=$pkgver"
  nemo-fix-csd-position.patch
)
b2sums=('261db29c90eda1f1b66003179cda63c64b556a25501d127640116000143851e233a78cce1fdaa8f78e2db2f2057bd281a9a49e74cf91324b88532e643e141ed3'
        'dd2096c0da8fddd911d40dea99cf02462aa0480c9e524c0a5ef6415e8aeb1c273165d5247028f5234e357dd282dfd8ea6c8917fc81b91be7fed27c651c08b8f0')

prepare() {
  cd $pkgname

  # Fix desktop window position with client-side decorations
  git apply -3 ../nemo-fix-csd-position.patch
}

build() {
  artix-meson $pkgname build \
    --libexecdir=lib/$pkgname \
    -D gtk_doc=true \
    -D gtk_layer_shell=true
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
}
