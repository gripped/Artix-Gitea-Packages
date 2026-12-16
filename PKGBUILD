# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Alexander F. Rødseth <xyproto@archlinux.org>
# Contributor: Eric Belanger <eric@archlinux.org>
# Contributor: Jo Christian Bergskås <jcberg@gmail.com>

pkgname=fceux
pkgver=2.8.1
pkgrel=2
pkgdesc='Fast and ultra-compatible NES/Famicom emulator'
arch=(x86_64)
url='https://github.com/TASEmulators/fceux'
license=(GPL-2.0-or-later)
depends=(gd libarchive lua minizip qt6-base sdl2)
makedepends=(cmake git glu mesa setconf)
optdepends=('ffmpeg: for recording')
source=("git+$url#tag=v$pkgver"
        fix-x264-x265-pic_struct.patch)
b2sums=('9b89b9b6927447628670817fcb90df031b619deae53ae00840a65cd2a95518b6e00e127956921ec146ef22a5d1c79d0e1e9da510512f5a2331db3f19420d7db9'
        '2b37af76fd5d620ac931d55bcbe3a00898e898f8887a7f3057546a82380f48c0b805e107810bfccf6b6931d26253076ebf948266eac5a765c3a1faeef9d75aa2')

prepare() {
  cd $pkgname

  patch -Np1 -i ../fix-x264-x265-pic_struct.patch

  sed -i 's/-interim git//g' src/version.h
  setconf scripts/genGitHdr.sh GIT_URL "'""${source:4:34}""'"
  setconf scripts/genGitHdr.sh GIT_REV "${source#*=}"
}

build() {
  cmake \
    -B build \
    -D CMAKE_C_FLAGS="$CFLAGS -fPIC -w" \
    -D CMAKE_CXX_FLAGS="$CXXFLAGS -I /usr/include/minizip -fPIC -w" \
    -D CMAKE_INSTALL_PREFIX=/usr \
    -D QT6=ON \
    -D OpenGL_GL_PREFERENCE=LEGACY \
    -S $pkgname
  make -C build
}

package() {
  DESTDIR="$pkgdir" make -C build install
  install -d "$pkgdir/usr/share/doc/$pkgname"
  cp -r $pkgname/documentation/* "$pkgdir/usr/share/doc/$pkgname/"
  install -Dm644 $pkgname/changelog.txt \
    "$pkgdir/usr/share/doc/$pkgname/changelog.txt"
}
