# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>

pkgname=artix-appstream-generator
pkgver=1.0
pkgrel=1
pkgdesc='Tool to generate appstream files for Artix init scripts'
url='https://gitea.artixlinux.org/artix/artix-appstream-generator'
arch=('any')
depends=('bash')
makedepends=('git')
groups=('artix-tools')
source=("git+https://gitea.artixlinux.org/artix/artix-appstream-generator#tag=$pkgver")
sha512sums=('f09d26976570683f282d0816a01e22fe8af5dd954cfbb7e5715060fa09282a6fbe9b79660f9d3391cb93de2f9abfdbd125c16170036800998b7a8fffb24612a3')

package() {
  DESTDIR="$pkgdir" PREFIX=/usr make -C artix-appstream-generator
}
