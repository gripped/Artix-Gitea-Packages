# Maintainer: artist for Artix Linux

pkgname=ly-openrc
pkgver=20261208
pkgrel=1
pkgdesc="OpenRC ly init script"
arch=('any')
url='https://gitea.artixlinux.org/packages/ly-openrc'
license=('GPL-2.0-or-later')
provides=('init-displaymanager')
depends=('ly' 'openrc')
conflicts=('init-displaymanager')
source=("ly.initd")
sha256sums=('d5d6ed360a2af92dfd3431ae57cfd2746ac66c13b10bf02615e2df7dc902ca06')

package() {
    install -Dm755 "$srcdir/ly.initd" "$pkgdir/etc/init.d/ly"
}

