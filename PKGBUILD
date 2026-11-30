# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-rubytest
pkgver=0.10.0
pkgrel=1
pkgdesc='Core API for Ruby Universal Test Harness'
arch=(any)
url='https://github.com/rubyworks/rubytest'
license=(BSD-2-Clause)
depends=(
  ruby
  ruby-ansi
)
makedepends=(
  git
  ruby-rdoc
)
checkdepends=(
  ruby-ae
  ruby-erb
  ruby-qed
)
conflicts=('ruby-rubytest-cli')
replaces=('ruby-rubytest-cli')
options=(!emptydirs)
source=(git+https://github.com/rubyworks/rubytest.git#tag=v$pkgver)
sha256sums=('ba23850483465d748c916c1a10db0930149acab21527224ce4822bc7f76df34d')

build() {
  local _gemdir="$(gem env gemdir)"
  cd rubytest
  gem build rubytest.gemspec
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    rubytest-$pkgver.gem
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
  cd rubytest
  GEM_HOME="tmp_install/$_gemdir" qed -Ilib
}

package() {
  cd rubytest
  cp -a tmp_install/* "$pkgdir"/
  install -Dm644 LICENSE.txt -t "$pkgdir"/usr/share/licenses/$pkgname/
}
