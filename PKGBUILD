# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-timecop
pkgver=0.9.12
pkgrel=1
pkgdesc='A gem providing "time travel" and "time freezing" capabilities, making it dead simple to test time-dependent code'
arch=(any)
url='https://github.com/travisjeffery/timecop'
license=(MIT)
depends=(
  ruby
)
makedepends=(
  git
  ruby-rdoc
)
checkdepends=(
  ruby-activesupport
  ruby-minitest-rg
  ruby-mocha
  ruby-pry
  ruby-rake
)
options=(!emptydirs)
source=(git+https://github.com/travisjeffery/timecop.git#tag=v$pkgver)
sha256sums=('2a5837c0e0faa7d98fea9082e62213215d332234a011f51214f7cc05615d95b0')

prepare() {
  cd timecop
  sed '/bundler/d' -i Rakefile test/*.rb
}

build() {
  local _gemdir="$(gem env gemdir)"
  cd timecop
  gem build timecop.gemspec
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    timecop-$pkgver.gem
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
  cd timecop
  GEM_HOME="tmp_install/$_gemdir" rake
}

package() {
  cd timecop
  cp -a tmp_install/* "$pkgdir"/
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
