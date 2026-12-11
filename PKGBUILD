# Maintainer: Felix Yan <felixonmars@archlinux.org>

pkgname=python-parse-type
pkgver=0.6.6
pkgrel=3
pkgdesc="Simplifies to build parse types based on the parse module"
url="https://github.com/jenisys/parse_type"
license=('MIT')
arch=('any')
depends=('python-parse')
makedepends=('python-build' 'python-installer' 'python-setuptools' 'python-setuptools-scm' 'python-wheel')
checkdepends=('python-pytest')
source=("https://github.com/jenisys/parse_type/archive/v$pkgver/$pkgname-$pkgver.tar.gz"
        "parse-type-0.6.6-parse-1.2.2.patch"
        "parse-type-0.6.6-drop-six.patch")
sha512sums=('abef14f38045913287fd41a19c6fab90d3771cea223bf26f543dfcf9f67b404a659a0f24d5ac71c3bc7c1490b1773ed63a85363734594e7cce4d4b4dc646ee75'
            '4d4da03f97587503b8dd127b44105c1e215c63ab5724cfe8d84ade52b8cd79d7db6d3eb7da08723a588c94f0dcc246e120c93da14f0d0896197a8a452fbe26bf'
            '838357084d4531f2b7af4edae83d4cb0ffb10dcc1179c57ca65a0ca5eba392497e43779f446cc472bf97fcf2f5b864d85ed118985a207671343c03979c30697c')

prepare() {
  cd parse_type-$pkgver
  # https://github.com/jenisys/parse_type/pull/26
  # tests: fix test_numbered for parse >= 1.22.2
  patch -Np1 -i ../parse-type-0.6.6-parse-1.2.2.patch
  patch -Np1 -i ../parse-type-0.6.6-drop-six.patch
}

build() {
  cd parse_type-$pkgver
  python -m build -nw
}

check() {
  cd parse_type-$pkgver
  pytest -o addopts=''
}

package() {
  cd parse_type-$pkgver
  python -m installer -d "$pkgdir" dist/*.whl
  install -Dm644 LICENSE -t "$pkgdir"/usr/share/licenses/$pkgname/
}
