# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: alphazo <alphazo@gmail.com>

pkgname=sshuttle
pkgver=2.1.0
pkgrel=1
pkgdesc='Transparent proxy server that forwards all TCP packets over ssh'
arch=('any')
url="https://github.com/sshuttle/sshuttle"
license=('LGPL-2.1-or-later')
depends=('iptables' 'openssh' 'net-tools' 'python')
makedepends=('git' 'python-sphinx' 'python-build' 'python-installer' 'python-hatchling')
checkdepends=('python-pytest')
backup=('etc/sshuttle/tunnel.conf' 'etc/sshuttle/prefixes.conf')
source=("git+https://github.com/sshuttle/sshuttle.git#tag=v$pkgver"
         'prefixes.conf' 'tunnel.conf')
sha512sums=('83b115750847830638edc824b6580b1bd565666b3fb39e9e926762da868700aa74a8f8d38b42686db8bffdd295eda2624743ec8194e5dc4fde0e5681e9e87901'
            'cc5a5dee7991c7641fa8a4fb356e1977aa9d1cbfed63cb5ebf8732c4de76be841f66d9267472e70578b176f528d8cfb4f75e634d5d915f4c8bcdc0b801db8a13'
            'acd3d0024d4604cc6a96609286c3f27bce2f0b70a068f58a2110dacc235b22ba7cd83c8989f46d0a9391eda7d272040bb3b1b2c547ae3fa0c9f61bef0a187dda')

prepare() {
  cd sshuttle
  sed -i '/--cov/d' setup.cfg
}

build() {
  cd sshuttle
  python -m build -nw

  cd docs
  make man
}

check() {
  cd sshuttle
#  PYTHONPATH="$PWD" pytest
}

package() {
  cd sshuttle
  python -m installer -d "$pkgdir" dist/*.whl

  install -Dm644 docs/_build/man/sshuttle.1 "$pkgdir"/usr/share/man/man1/sshuttle.1

  install -d "$pkgdir"/etc/sshuttle
  install -m644 "$srcdir"/{tunnel.conf,prefixes.conf} "$pkgdir"/etc/sshuttle
}
