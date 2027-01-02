# Maintainer: BlackIkeEagle <ike DOT devolder AT gmail DOT com>
# Contributor: Sergej Pupykin <pupykin.s+arch@gmail.com>
# Contributor: Jens Adam <jra@byte.cx>

pkgname=fpc-src
pkgver=3.2.4
pkgrel=1
pkgdesc='Sources for the FreePascal compiler (required by the Lazarus IDE)'
url='https://www.freepascal.org/'
license=('GPL')
arch=('any')
options=('!strip' 'staticlibs')
source=("https://downloads.sourceforge.net/project/freepascal/Source/${pkgver}/fpcbuild-${pkgver}.source.tar.gz")
sha512sums=('4a602fb90e8e180900535c428dd8cf0195eaf58bf633ad7842a45ab41ea2a4995218cafa7adb335178a7406079a178d2ac96605bd219a431e1649593394e48ff')

package() {
  cd "$srcdir"/fpcbuild-$pkgver/fpcsrc
  mkdir -p "$pkgdir"/usr/lib/fpc/src
  cp -R . "$pkgdir"/usr/lib/fpc/src
}
