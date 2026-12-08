# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>

pkgname=artix-appstream-generator
pkgver=1.2
pkgrel=1
pkgdesc='Tool to generate appstream files for Artix init scripts'
url='https://gitea.artixlinux.org/artix/artix-appstream-generator'
arch=('any')
depends=('bash')
makedepends=('git')
groups=('artix-tools')
source=("git+https://gitea.artixlinux.org/artix/artix-appstream-generator#tag=$pkgver")
sha512sums=('24aaaa2a49b70f7a68bfb3d317bb559d5a0cbefa4dba2e0cb7398cd316373f3ac9ea435f43ae983f1ced1e993d35c5ae573c822227c20fe53173cf643bd60159')

package() {
  DESTDIR="$pkgdir" PREFIX=/usr make -C artix-appstream-generator
}
