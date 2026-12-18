# Maintainer: Johannes Löthberg <johannes@kyriasis.com>
# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: hydro <hydro@freenet.de>

pkgbase=mediainfo
pkgname=(mediainfo mediainfo-gui)
pkgver=26.12
pkgrel=1
pkgdesc='Supplies technical and tag information about media files'
arch=(x86_64)
url='https://mediaarea.net'
license=(BSD-2-Clause)
depends=(
  "libmediainfo=$pkgver"
  libzen
  libstdc++
  libgcc
  glibc
)
makedepends=(wxwidgets-gtk3)
source=("$pkgname-$pkgver.tar.gz::https://github.com/MediaArea/MediaInfo/archive/v$pkgver.tar.gz")
sha512sums=('b6de8289219390ca363985df764b6f2fa3d5a9d5d6772148f2ab066b4890ba6c8270c537fd8e7daaa7fd0e29418c8afa5410d1408b2e8afb46a891e3f9403d49')
b2sums=('ee1b38d5d4a93949fe69e3270ddaeacec5d92abe83237ac922b114dd5bd8469c2d06c38b18d1f09a5dd0a709376516f4acc12a9f367c3bd560802de580665d1b')

prepare() {
  cd MediaInfo-$pkgver
# Install service menus in modern path
  sed -e 's|kservices5/ServiceMenus|kio/servicemenus|g' -i Project/GNU/GUI/Makefile.am
}

build() {
  cd "MediaInfo-$pkgver"

  pushd Project/GNU/CLI
  ./autogen.sh
  ./configure --prefix=/usr
  make
  popd

  pushd Project/GNU/GUI
  ./autogen.sh
  ./configure --prefix=/usr
  make
  popd
}

package_mediainfo() {
  pkgdesc+=' (CLI interface)'

  cd "MediaInfo-$pkgver/Project/GNU/CLI"

  make DESTDIR="$pkgdir" install

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" "$srcdir/MediaInfo-$pkgver/LICENSE"
}

package_mediainfo-gui() {
  pkgdesc+=' (GUI interface)'
  depends+=(
    wxwidgets-common
    wxwidgets-gtk3
    hicolor-icon-theme
  )

  cd "MediaInfo-$pkgver/Project/GNU/GUI"

  make DESTDIR="$pkgdir" install

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" "$srcdir/MediaInfo-$pkgver/LICENSE"
}
