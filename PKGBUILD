# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-sqlite-vec
pkgver=0.1.9
pkgrel=1
pkgdesc="Python bindings for the sqlite-vec SQLite extension"
arch=('x86_64')
url="https://github.com/asg017/sqlite-vec"
license=('MIT OR Apache-2.0')
depends=('glibc' 'python' 'sqlite')
makedepends=('gettext' 'git' 'python-installer' 'sqlite-dist')
checkdepends=('python-numpy' 'python-pytest' 'python-syrupy')
optdepends=('python-numpy: register NumPy arrays as static vector tables')
source=("git+https://github.com/asg017/sqlite-vec.git#tag=v$pkgver")
sha512sums=('38acff2fc110f138ae0188b7335e434614f2a7ba27a1d69666525b286866a78c5a540a4e215b5e0828de66325aa6328fba84da49b0e521c34464b9feb686e3a6')

build() {
  cd sqlite-vec
  make sqlite-vec.h
  mkdir -p dist/linux-x86_64
  gcc $CFLAGS $CPPFLAGS -fPIC -shared -Wall -Wextra -O3 \
    sqlite-vec.c -o dist/linux-x86_64/vec0.so $LDFLAGS -lm
  sqlite-dist build --set-version "$pkgver"
}

check() {
  cd sqlite-vec
  cp dist/linux-x86_64/vec0.so dist/vec0.so
  python -m pytest tests/test-*.py
}

package() {
  cd sqlite-vec
  python -m installer --destdir="$pkgdir" \
    .sqlite-dist/pip/*.whl
  install -Dm644 LICENSE-MIT LICENSE-APACHE -t "$pkgdir"/usr/share/licenses/$pkgname/
}

# vim:set ts=2 sw=2 et:
