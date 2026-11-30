# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-lemon
pkgver=0.9.4
pkgrel=1
pkgdesc='Pucker-Strength Unit Testing'
arch=(any)
url='https://github.com/rubyworks/lemon'
license=(BSD-2-Clause)
depends=(
  ruby
  ruby-ae
  ruby-ansi
  ruby-rubytest
)
makedepends=(
  git
  ruby-rdoc
)
checkdepends=(
  ruby-erb
  ruby-qed
)
options=(!emptydirs)
source=(git+https://github.com/rubyworks/lemon.git#tag=v$pkgver)
sha256sums=('77646b4ed426bddcd066d4027bfc1d57f79bc3ab2fa30bf5750acc1db3f9f9fa')

build() {
  local _gemdir="$(gem env gemdir)"
  cd lemon
  gem build lemon.gemspec
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    lemon-$pkgver.gem
  find "tmp_install/$_gemdir/gems/" \
    -type f \
    \( \
        -iname "*.o" -o \
        -iname "*.c" -o \
        -iname "*.so" -o \
        -iname "*.time" -o \
        -iname "gem.build_complete" -o \
        -iname "Makefile" \
    \) \
    -delete
  rm -r tmp_install/$_gemdir/cache
}

check() {
  local _gemdir="$(gem env gemdir)"
  cd lemon
  PATH="$PWD/tmp_install/usr/bin:$PATH" GEM_HOME="tmp_install/$_gemdir" qed
}

package() {
  cd lemon
  cp -a tmp_install/* "$pkgdir"/
  install -Dm644 LICENSE.txt -t "$pkgdir"/usr/share/licenses/$pkgname/
}
