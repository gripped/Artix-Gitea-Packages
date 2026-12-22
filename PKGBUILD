# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alex Filgueira <alexfilgueira (at antergos.com)>
# Contributor: Nate Simon <aurpkg (at natesimon.net)>

pkgname=xapp
pkgver=3.4.5
pkgrel=1
pkgdesc="Common library for X-Apps project"
arch=(x86_64)
url='https://github.com/linuxmint/xapp'
license=('GPL-3.0-only AND LGPL-3.0-only')
depends=(
  bash
  cairo
  dconf
  gdk-pixbuf2
  glib2
  glibc
  gtk-layer-shell
  gtk3
  hicolor-icon-theme
  libdbusmenu-gtk3
  libgcc
  libgnomekbd
  libx11
  pango
  python
  python-gobject
  python-setproctitle
  wayland
  xapp-symbolic-icons
)
makedepends=(
  git
  glib2-devel
  gobject-introspection
  meson
  vala
)
provides=(xapps)
conflicts=(xapps)
replaces=(xapps)
source=("git+https://github.com/linuxmint/xapp.git#tag=$pkgver")
sha256sums=('50bfa42f6b5b9b14670018231307a278249ea9d9a7a0adee79788c24708cc479')
b2sums=('dcaa947c9077e5a6fd6ce787e67d266aa727991960937d1bbc68b6e2b8ce12d8dcee85e1cb432ca73c6783dfa11811c97694cb52856e70f7af3d9c9b3baa402b')

build() {
  artix-meson $pkgname build \
    -D docs=true
  meson compile -C build
}

package(){
  meson install -C build --destdir="$pkgdir"

  # byte-compile python modules since meson does not implement autotools’ py-compile.
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  python -m compileall -o 0 -o 1 -o 2 --hardlink-dupes -s "$pkgdir" "$pkgdir"$site_packages
}
