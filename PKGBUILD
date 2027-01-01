# Maintainer: Balló György <ballogyor+arch at gmail dot com>
# Contributor: Eric Bélanger <eric@archlinux.org>

pkgname=fvwm3
pkgver=1.1.6
pkgrel=2
pkgdesc='Virtual window manager for the X windows system, originally derived from twm'
arch=(x86_64)
url='https://www.fvwm.org/'
license=(GPL-2.0-or-later)
depends=(
  bash
  cairo
  fontconfig
  fribidi
  glib2
  glibc
  libevent
  libice
  libpng
  librsvg
  libsm
  libx11
  libxcursor
  libxext
  libxfixes
  libxft
  libxpm
  libxrandr
  libxrender
  perl
  python
  python-pyxdg
)
makedepends=(
  asciidoctor
  git
  go
  libxkbcommon
  meson
  xtrans
)
optdepends=(
  'dmenu: Default run command'
  'python-pillow: Resize application menu icons'
  'stalonetray: System tray support'
  'xterm: Default terminal emulator'
)
source=(
  "git+https://github.com/fvwmorg/fvwm3.git#tag=$pkgver"
  fvwm3-reference.patch
  fvwm3-svg.patch
  fvwm3-locale.patch
  fvwm3-prefix.patch
)
b2sums=(
  8897a49f07a72b93349c0957e53019230bd193c0154428faa8c468825b868583e5d13cafb6d4407103b3420e899b35ebbe1490cad9cb700d59af086d098f9c44
  418a14c1cb5a7e22d72900914cd40175dd0b193d88e6cd0b43148014c2d350361979095e32d389258ee33570f5e8ca5a76e606fdb38eeb31f50305fc6f8efd6c
  5486f0f6015290821425b20b75ef3abce187ecf1400e949cec2493a209266e808528d5715572894f8efe2e6a6034dd3ca908a5a527f7b14c75a26fc85a985092
  3789d02082a4efebd9a0875fb167cc4bac3a66bb52e7109aafdb048a39c4ce798c4f67c39a17b95b4c7c10e5119d916e70a7d0e22343909b3e139944cdaf2c1b
  5e424ccc292599806291931b46fb510cf39dc52ff70e44d43aeb68058a9bcddc8cffa31eec434e7e19a7dc94f4339db4b809fccffac8182af727b62661105853
)

prepare() {
  cd $pkgname

  # Fixes for fvwm-menu-desktop
  # https://github.com/fvwmorg/fvwm3/pull/1367
  git apply -3 ../fvwm3-reference.patch
  # https://github.com/fvwmorg/fvwm3/pull/1368
  git apply -3 ../fvwm3-svg.patch
  # https://github.com/fvwmorg/fvwm3/pull/1369
  git apply -3 ../fvwm3-locale.patch
  # https://github.com/fvwmorg/fvwm3/pull/1370
  git apply -3 ../fvwm3-prefix.patch

  cd bin/FvwmPrompt
  export GOPATH="$srcdir"
  go mod download -modcacherw
}

build() {
  export CGO_CPPFLAGS="$CPPFLAGS"
  export CGO_CFLAGS="$CFLAGS"
  export CGO_CXXFLAGS="$CXXFLAGS"
  export CGO_LDFLAGS="$LDFLAGS"
  export GOPATH="$srcdir"
  export GOFLAGS="-buildmode=pie -trimpath -ldflags=-linkmode=external -mod=readonly -modcacherw"

  artix-meson $pkgname build \
    -D mandoc=true
  meson compile -C build
}

package() {
  meson install -C build --destdir "$pkgdir"
  install -Dm644 -t "$pkgdir/usr/share/licenses/$pkgname/" $pkgname/COPYING
}
