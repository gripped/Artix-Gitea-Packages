# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>

pkgname=ruby-qed
pkgver=3.0.2
pkgrel=1
pkgdesc='Quality Ensured Documentation'
arch=(any)
url='https://github.com/rubyworks/qed'
license=(BSD-2-Clause)
depends=(
  ruby
  ruby-ansi
  ruby-brass
  ruby-kramdown
)
makedepends=(
  git
  ruby-rdoc
)
checkdepends=(
  ruby-ae
)
options=(!emptydirs)
source=(git+https://github.com/rubyworks/qed.git#tag=$pkgver)
sha256sums=('8dd19f2ec3e5c4c34abcfc60036aa52b9c12171ea0df4179fcfdfd4b9f768dfb')

build() {
  local _gemdir="$(gem env gemdir)"
  cd qed
  gem build qed.gemspec
  gem install \
    --local \
    --verbose \
    --ignore-dependencies \
    --no-user-install \
    --install-dir "tmp_install/$_gemdir" \
    --bindir "tmp_install/usr/bin" \
    qed-$pkgver.gem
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
  cd qed
  PATH="$PWD/tmp_install/usr/bin:$PATH" GEM_HOME="tmp_install/$_gemdir" qed
}

package() {
  cd qed
  cp -a tmp_install/* "$pkgdir"/
  install -Dm644 LICENSE.txt -t "$pkgdir"/usr/share/licenses/$pkgname/
}
