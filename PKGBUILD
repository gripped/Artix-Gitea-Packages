# Maintainer: Balló György <ballogyor+arch at gmail dot com>
# Contributor: Lex Black <autumn-wind@web.de>
# Contributor: Alexander F Rødseth <xyproto@archlinux.org>
# Contributor: Thomas S Hatch <thatch45@gmail.com>
# Contributor: Corrado 'bardo' Primier <corrado.primier@mail.polimi.it>
# Contributor: Jochem Kossen <j.kossen@home.nl>
# Contributor: Daniel J Griffiths <ghost1227@archlinux.us>

pkgname=scite
pkgver=5.7.0
pkgrel=1
pkgdesc='Editor with facilities for building and running programs'
arch=(x86_64)
url='https://www.scintilla.org/SciTE.html'
license=(HPND)
depends=(
  at-spi2-core
  cairo
  gdk-pixbuf2
  glib2
  glibc
  gtk3
  hicolor-icon-theme
  libgcc
  libstdc++
  pango
)
backup=(usr/share/scite/SciTEGlobal.properties)
source=(
  "https://www.scintilla.org/${pkgname}${pkgver//./}.tgz"
  SciTE.appdata.xml
)
b2sums=('7299219815e4ced86d4fee8f4b8062c0f4a500995c97844b5c2c59e0f9e26ef219cb110f91ecfb9625fe1228946a2d521325347174b0cf086ced08f3559af6af'
        '684e8072881bb507dcdb47159ce69b0c9de017512f80d2bce1efc721ff73afdd503dac69c9e8f8ba9c55ce7dac68a6cf7815b4d7c2638c1a18506ad51edfd58d')

prepare() {
  sed -i 's/xdg-open/gio open/' scite/src/*.properties
  sed -i 's|pixmapdir=$(datadir)/pixmaps|pixmapdir=$(datadir)/icons/hicolor/48x48/apps|
          s|pixmapdir)/Sci48M.png|pixmapdir)/SciTE.png|' scite/gtk/makefile
  sed -i 's/Sci48M/SciTE/' scite/gtk/{SciTEGTK.cxx,SciTE.desktop}
}

build() {
  make -C lexilla/src
  make -C scintilla/gtk GTK3=1
  make -C scite/gtk GTK3=1
}

package() {
  make -C scite/gtk DESTDIR="$pkgdir" GTK3=1 install
  install -Dm644 -t "$pkgdir/usr/share/licenses/$pkgname/" scite/License.txt
  install -Dm644 -t "$pkgdir/usr/share/metainfo/" SciTE.appdata.xml
  ln -s SciTE "$pkgdir/usr/bin/scite"
}
