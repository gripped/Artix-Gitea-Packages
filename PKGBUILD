# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Thayne McCombs <astrothayne@gmail.com>

pkgname=dart-sass
pkgver=2.3.0
pkgrel=1
pkgdesc='Sass makes CSS fun again'
arch=(x86_64)
url='http://sass-lang.com/'
license=(MIT)
depends=(glibc)
makedepends=(git dart buf)
options=(!strip)
provides=(sass)
conflicts=(ruby-sass)
_sass_version=3.4.0
source=(
  "$pkgname::git+https://github.com/sass/dart-sass.git#tag=$pkgver"
  "github.com-sass-sass::git+https://github.com/sass/sass.git#tag=embedded-protocol-$_sass_version"
)
sha512sums=('0204f667ab5818bc44712b0e923553c964da137f324c113edc90f11c0add719f358f196dfebd23b367e826deff4e791e1a7b03a70f0e43300fd524925f541c2b'
            '26989a56b4c8b6f9bbe4e26fe017a6223f7f205dc3837da96d35c6918964cf5b12e83e4a02c309293ca4d30750f6a2524632c056989f0a0574b7680947fa8144')
b2sums=('317bdd172aaa9acabf03a8e93be77a82687a2d65768f6cff8ce0eed282463b6ad272348f8683a037a78ab42437c4fbfd83fa7e7c711694b25a5af94671c2711f'
        '381a420a60e43dc40b03f52efa2d15b01143e997bbe9283ea84ab1d15403a5c43dcc1f3ea9415fcb678b88ea17557f49256ea7454abea393ae467e658fd9ba0c')

prepare() {
  cd "$pkgname"

  mkdir -p build
  ln -sf "$srcdir/github.com-sass-sass" build/language

  # disable analytics
  dart --disable-analytics

  # download dependencies
  dart pub get
}

build() {
  cd "$pkgname"

  UPDATE_SASS_PROTOCOL=false dart run grinder protobuf
  dart compile exe \
    -Dversion=$pkgver \
    -Dprotocol-version=$(cat build/language/spec/EMBEDDED_PROTOCOL_VERSION) \
    -o sass \
    bin/sass.dart
}

package() {
  cd "$pkgname"

  # binary
  install -vDm755 -t "$pkgdir/usr/bin" sass

  # embedded-protocol protobuf file
  install -vDm644 -t "$pkgdir/usr/share/$pkgname" build/language/spec/embedded_sass.proto

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
