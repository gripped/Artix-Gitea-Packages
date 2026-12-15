# Maintainer: David Runge <dvzrv@archlinux.org>

pkgname=lib32-pcre2
_name="${pkgname#lib32-}"
pkgver=10.50
pkgrel=1
pkgdesc='A library that implements Perl 5-style regular expressions. 2nd version (32-bit)'
arch=(x86_64)
url='https://github.com/PCRE2Project/pcre2'
license=(
  BSD-2-Clause
  'BSD-3-Clause WITH PCRE2-exception'
)
depends=(
  lib32-glibc
  "$_name=$pkgver"
)
makedepends=(
  git
  lib32-bzip2
  lib32-readline
  lib32-zlib
)
provides=(libpcre2-{8,16,32,posix}.so)
source=(
  $_name::git+$url?signed#tag=$_name-$pkgver
  sljit::git+https://github.com/zherczeg/sljit.git
)
sha512sums=('0691356653e171f907ed9922bb91abc4d4c69868567d99352a7f3e92e6d24f2a1a160a081e6b91079eb8ccfba94d810a4ce86c919b18bee81cc98ba5e1f563a5'
            'SKIP')
b2sums=('667011cc80f050e351b82b49e8479cbb3512401b5a75cd2e8eb89f997e8f036c1790be7613128f787ef5fcdfc7a71ddbbc22413269564cf6517cddd6d49107b0'
        'SKIP')
validpgpkeys=(
  45F68D54BBE23FB3039B46E59766E084FB0F43D8  # Philip Hazel <ph10@hermes.cam.ac.uk>
  A95536204A3BB489715231282A98E77EB6F24CA8  # Nicholas Wilson <nicholas@nicholaswilson.me.uk>
)

prepare() {
  cd $_name

  git submodule init
  git config submodule."deps/sljit".url ../sljit
  git -c protocol.file.allow=always submodule update

  ./autogen.sh

  # extract licenses
  cp -v deps/sljit/LICENSE ../BSD-2-Clause.txt
  sed -n '70,94p' LICENCE.md > ../BSD-3-Clause.txt
  sed -n '100,104p' LICENCE.md > ../PCRE2-exception.txt
}

build() {
  local configure_options=(
    --enable-jit
    --enable-pcre2-16
    --enable-pcre2-32
    --enable-pcre2grep-libbz2
    --enable-pcre2grep-libz
    --enable-pcre2test-libreadline
    --libdir=/usr/lib32
    --prefix=/usr
  )

  cd $_name

  export CFLAGS+=" -m32"
  export CXXFLAGS+=" -m32"
  export LDFLAGS+=" -m32"
  export PKG_CONFIG_PATH='/usr/lib32/pkgconfig'

  ./configure "${configure_options[@]}"
  make
}

check() {
  make -j1 check -C $_name
}

package() {
  make DESTDIR="$pkgdir" install -C $_name

  rm -rv "$pkgdir"/usr/{bin,share,include}

  install -Dm644 ./*.txt -t "$pkgdir/usr/share/licenses/$pkgname/"
}

# vim:set sw=2 sts=-1 et:
