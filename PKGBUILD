# Maintainer: artist for Artix Linux

pkgname=limine-snapper-sync-openrc
pkgver=20260624
pkgrel=2
pkgdesc="OpenRC limine-snapper-sync init script"
arch=('any')
url="https://gitea.artixlinux.org/packages/limine-snapper-sync-openrc"
license=('GPL-2.0-or-later')
depends=('limine-snapper-sync')
groups=('openrc-galaxy')
source=("limine-snapper-sync.initd")
sha256sums=('629609dbd1f369daf68a6ed60b05781948b0fbe349d7f883462b8843af81e961')

package() {
    install -Dm755 "$srcdir/limine-snapper-sync.initd" "$pkgdir/etc/init.d/limine-snapper-sync"
}

 
