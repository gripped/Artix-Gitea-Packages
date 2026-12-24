# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-redcloth
pkgver=4.4.0
pkgrel=1
pkgdesc='Textile parser for Ruby'
arch=(x86_64)
url='https://github.com/jgarber/redcloth'
license=(MIT)
depends=(
  ruby
)
makedepends=(
  ragel6
  ruby-bundler
  ruby-diff-lcs
  ruby-rake
  ruby-rake-compiler
  ruby-rspec
)
options=(!emptydirs)
source=(https://github.com/jgarber/redcloth/archive/v$pkgver/$pkgname-$pkgver.tar.gz)
sha256sums=('9cb2b840dfd51a696bc7001fd45d7ae3dc610330291f9cc2bc34530ef0dd3edc')

prepare() {
  cd redcloth-$pkgver
  sed -r -e 's|~>|>=|' -i redcloth.gemspec Gemfile
}

build() {
  local _gemdir="$(gem env gemdir)"
  cd redcloth-$pkgver
  rake ragel
  gem build redcloth.gemspec
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    RedCloth-$pkgver.gem

  # remove unreproducible files
  rm --force --recursive --verbose \
    "tmp_install${_gemdir}/cache/" \
    "tmp_install${_gemdir}/gems/${_gemname}-${pkgver}/vendor/" \
    "tmp_install${_gemdir}/doc/${_gemname}-${pkgver}/ri/ext/"

  find "tmp_install${_gemdir}/gems/" \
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

  find "tmp_install${_gemdir}/extensions/" \
    -type f \
    \( \
      -iname "mkmf.log" -o \
      -iname "gem_make.out" \
    \) \
    -delete
}

check() {
  local _gemdir="$(gem env gemdir)"
  cd redcloth-$pkgver
  GEM_HOME="tmp_install/$_gemdir" rspec
}

package() {
  cd redcloth-$pkgver
  cp -a tmp_install/* "$pkgdir"/
  install -Dm644 LICENSE.txt -t "$pkgdir"/usr/share/licenses/$pkgname/
}
