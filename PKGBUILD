# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>

pkgname=artix-appstream-generator
pkgver=1.1
pkgrel=1
pkgdesc='Tool to generate appstream files for Artix init scripts'
url='https://gitea.artixlinux.org/artix/artix-appstream-generator'
arch=('any')
depends=('bash')
makedepends=('git')
groups=('artix-tools')
source=("git+https://gitea.artixlinux.org/artix/artix-appstream-generator#tag=$pkgver")
sha512sums=('adb53b8409a2688887d8721fa61583b296e9de75922daf12e3f50cd0e0835843cc4521138ddef387115d32e561ad9cd386622e7c662762c668b2b4bb7bb68e56')

package() {
  DESTDIR="$pkgdir" PREFIX=/usr make -C artix-appstream-generator
}
