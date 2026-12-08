# Maintainer: Dudemanguy <dudemanguy@artixlinux.org>

pkgname=artix-appstream-generator
pkgver=1.2.1
pkgrel=1
pkgdesc='Tool to generate appstream files for Artix init scripts'
url='https://gitea.artixlinux.org/artix/artix-appstream-generator'
arch=('any')
depends=('bash')
makedepends=('git')
groups=('artix-tools')
source=("git+https://gitea.artixlinux.org/artix/artix-appstream-generator#tag=$pkgver")
sha512sums=('7fe1fe3e8a6f8b729bd4b81ee73c42fc29a99393963d24465113e55a375722c0adb419e4aaf47d1c61f4def62571c886b7fe35bd9197c7d8912c114d62df3889')

package() {
  DESTDIR="$pkgdir" PREFIX=/usr make -C artix-appstream-generator
}
