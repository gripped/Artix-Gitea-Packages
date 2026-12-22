# Maintainer: AndyRTR <andyrtr@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>

pkgname=xf86-video-intel
# https://cgit.freedesktop.org/xorg/driver/xf86-video-intel/log/
# https://gitlab.freedesktop.org/xorg/driver/xf86-video-intel/commits/master
_commit=4a64400ec6a7d8c0aba0e6a39b16a5e86d0af843 # master 2025-03-21
pkgver=2.99.917+939+g4a64400e
pkgrel=3
epoch=1
arch=(x86_64)
url="https://gitlab.freedesktop.org/xorg/driver/xf86-video-intel"
license=('MIT')
install=$pkgname.install
pkgdesc="X.org Intel i810/i830/i915/945G/G965+ video drivers"
depends=(
  glibc
  libdrm
  libpciaccess
  libx11
  libxcb
  libxdamage
  libxext
  libxfixes
  libxfont2
  libxrender
  libxshmfence
  libxvmc
  mesa
  pixman
  libudev
  xcb-util
)
makedepends=(
  xorg-server-devel
  'X-ABI-VIDEODRV_VERSION=28.0'
  libxv
  # additional deps for intel-virtual-output
  libxcursor
  libxinerama
  libxrandr
  libxss
  libxtst
  # additional for git snapshot
  git
)
optdepends=('libxrandr: for intel-virtual-output'
            'libxinerama: for intel-virtual-output'
            'libxcursor: for intel-virtual-output'
            'libxtst: for intel-virtual-output'
            'libxss: for intel-virtual-output')
replaces=('xf86-video-intel-uxa' 'xf86-video-intel-sna' ${pkgname//xf86/xlibre})
provides=('xf86-video-intel-uxa' 'xf86-video-intel-sna')
conflicts=('xorg-server<21.1.1' 'X-ABI-VIDEODRV_VERSION<28' 'X-ABI-VIDEODRV_VERSION>=29'
           'xf86-video-intel-sna' 'xf86-video-intel-uxa' 'xf86-video-i810' 'xf86-video-intel-legacy')
groups=('xorg-drivers')
source=(
  "git+https://anongit.freedesktop.org/git/xorg/driver/xf86-video-intel#commit=$_commit"
  sna-fix-abuse-of-ancient-AllocateFontPrivateIndex.patch::https://github.com/X11Libre/xf86-video-intel/commit/524563666c03db74ad84bf69c46ba770caf5b9b5.patch
)
sha256sums=('b407fc27dd3d755d24c939e31a1b605b4d788400fd25afebd0b40462d47acc95'
            'd0e19f8029db863e0e7e5356c1426619f5ede39f29c312d68e1f82f396f54423')
options=('!lto')

pkgver() {
  cd $pkgname
  git describe --tags | sed 's/-/+/g'
}

prepare() {
  cd $pkgname
  patch -Np1 < ../sna-fix-abuse-of-ancient-AllocateFontPrivateIndex.patch
  NOCONFIGURE=1 ./autogen.sh

#  mkdir build
}

build() {
  cd $pkgname

  # Since pacman 5.0.2-2, hardened flags are now enabled in makepkg.conf
  # With them, module fail to load with undefined symbol.
  # See https://bugs.archlinux.org/task/55102 / https://bugs.archlinux.org/task/54845
  export CFLAGS=${CFLAGS/-fno-plt}
  export CXXFLAGS=${CXXFLAGS/-fno-plt}
  export LDFLAGS=${LDFLAGS/-Wl,-z,now}

  ./configure --prefix=/usr \
    --libexecdir=/usr/lib \
    --with-default-dri=3
  sed -i -e 's/ -shared / -Wl,-O1,--as-needed\0/g' libtool
  make
#  cd build
#  artix-meson $pkgname build \
#   -Dwith-default-dri=3
#  ninja -C build
}

check() {
  cd $pkgname
  make check
#  meson test -C build
}

package() {
  cd $pkgname

  make DESTDIR="${pkgdir}" install

#  DESTDIR="$pkgdir" ninja -C build install

  install -m755 -d "${pkgdir}/usr/share/licenses/${pkgname}"
  install -m644 COPYING "${pkgdir}/usr/share/licenses/${pkgname}/"
}
