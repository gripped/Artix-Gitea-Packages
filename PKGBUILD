# Maintainer: Bruno Pagani <archange@archlinux.org>
# Contributor: Eli Schwartz <eschwartz@archlinux.org>
# Contributor: Alexandre Filgueira <alexfilgueira@antergos.com>

pkgname=cinnamon-translations
pkgver=6.8.3
pkgrel=1
pkgdesc='Translations for Cinnamon and Nemo'
arch=(any)
url='https://github.com/linuxmint/cinnamon-translations'
license=(GPL-2.0-or-later)
makedepends=(git)
source=("git+https://github.com/linuxmint/cinnamon-translations.git#tag=$pkgver")
b2sums=('d09a4288a8c28daf91fc897d07839a7acdea01a68c7540bca9f5504b2c3168f49f63a92a38c9552def326b77281e6019ce70cf11eaedb5c84abc00907a8dbfbd')

build() {
  cd $pkgname
  make
}

package() {
  cd $pkgname
  cp -r usr/ "$pkgdir"
}
