# Maintainer: Sl (Shahaf Levi) <arch@slsrepo.com>

pkgname=sl-artixinstall-git
pkgver=0.5.0.56
pkgrel=1
pkgdesc="Multi-init Artix edition of Arch Linux Installer TUI"
arch=('any')
url="https://github.com/slsrepo/t2archinstall-variants"
license=('Apache-2.0')
depends=('python' 'python-textual')
makedepends=('git' 'python')
provides=('sl-artixinstall' 'artixinstall')
conflicts=('sl-artixinstall' 'sl-archinstall')
source=(
  "installer::git+https://github.com/slsrepo/t2archinstall-variants.git"
  "t2archinstall::git+https://github.com/slsrepo/t2archinstall.git"
)
sha256sums=('SKIP' 'SKIP')

prepare() {
  cd "$srcdir/installer"
  python3 build-artix-installer.py sl-artixinstall --source "$srcdir/t2archinstall/t2archinstall.py"
}

check() {
  python3 -m py_compile "$srcdir/installer/sl-artixinstall"
}

package() {
  install -Dm755 "$srcdir/installer/sl-artixinstall" "$pkgdir/usr/bin/sl-artixinstall"
  ln -s sl-artixinstall "$pkgdir/usr/bin/artixinstall"
}
