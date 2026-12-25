# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@antergos.com>
# Contributor: Jan Alexander Steffens (heftig) <jan.steffens@gmail.com>

pkgname=cinnamon-session
pkgver=6.8.1
pkgrel=1
pkgdesc='The Cinnamon session handler'
arch=(x86_64)
url='https://github.com/linuxmint/cinnamon-session'
license=(GPL-2.0-or-later)
depends=(
  bash
  cinnamon-desktop
  dconf
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libcanberra
  libgcc
  libglvnd
  libice
  libsm
  libx11
  libxcomposite
  python
  python-gobject
  python-setproctitle
  libelogind
  xapp
)
optdepends=('cinnamon-translations: i18n')
makedepends=(
  git
  glib2-devel
  meson
  xtrans
)
source=("git+https://github.com/linuxmint/cinnamon-session.git#tag=$pkgver")
b2sums=('3f969df1b26655802f55f3c450866e95103b28cc41e3e92346b78148d4766d9e3f7060b3da9ed6c7b9ff9f4a3047c485fef8894682527139a7f004d8e4e133bd')

build() {
  artix-meson $pkgname build \
    --libexecdir=lib/$pkgname \
    -Dsystemd=disabled
  meson compile -C build
}

package() {
  meson install -C build --destdir="$pkgdir"
}
