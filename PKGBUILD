# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Cory Sanin <corysanin@artixlinux.org>

pkgname=artixlinux-appstream-data
pkgver=20261224
pkgrel=1
pkgdesc='Artix Linux application database for AppStream-based software centers'
arch=(any)
url='https://www.artixlinux.org'
license=(GPL)
depends=()
makedepends=()
source=()
noextract=()
_repos='system world galaxy lib32'
for _repo in $_repos; do
 source+=($_repo-$pkgver.xml.gz::https://gitea.artixlinux.org/corysanin/appstream-data-pkgbuild/releases/download/v$pkgver/$_repo-Components-x86_64.xml.gz
          $_repo-icons-48x48-$pkgver.tar.gz::https://gitea.artixlinux.org/corysanin/appstream-data-pkgbuild/releases/download/v$pkgver/$_repo-icons-48x48.tar.gz
          $_repo-icons-64x64-$pkgver.tar.gz::https://gitea.artixlinux.org/corysanin/appstream-data-pkgbuild/releases/download/v$pkgver/$_repo-icons-64x64.tar.gz
          $_repo-icons-128x128-$pkgver.tar.gz::https://gitea.artixlinux.org/corysanin/appstream-data-pkgbuild/releases/download/v$pkgver/$_repo-icons-128x128.tar.gz)
 noextract+=($_repo.xml.gz-$pkgver $_repo-icons-{48x48,64x64,128x128}-$pkgver.tar.gz)
done
sha256sums=('4ee7982fc2d6afc20aa0713b1a88c1711f6e7b9b8b1e1344e469e132ce22e754'
            '7989bb311baa38ef545250282aa065d23281c46dfb8faabe4c653487bdbded5c'
            '7989bb311baa38ef545250282aa065d23281c46dfb8faabe4c653487bdbded5c'
            '7989bb311baa38ef545250282aa065d23281c46dfb8faabe4c653487bdbded5c'
            '22cfe995bbafdd2ec65d27364835874a34d18a82d488f8b197311aa4514b5dc4'
            '040101b1f6de33410cac49138c6f0940d626abb4ee93e852ca340b4d1bfa7e2b'
            '334082dc97d4b41f78ecbdc23bce5c5bf8a40b8d8456aab11b8c78fa5b6b8576'
            '7881f656f0a46f90ededaff7b2c1b3e84f4da6d7410b75fef54cd8fe2c786630'
            '9586099323a0b960ee498ae6a785048017e990d25ccb8b6f2169d8d84631d402'
            '007214495f5303fa17032f05d35cf93820b0e3f6f5c0ac13d961d33cab3dde0e'
            '78cd7a875d592f410971adb80c0444d091325af1f007be8a4f893fcd8e1a87b9'
            '3e55cc29d39d1834ffe9fe91a3d23ef88d80b617713ddfebec31e387789fee91'
            '852edfb6158f09cf156cda35284a28f7a882d9a5c358fe0291e21e1b51ac55f4'
            'af72b3cd7cb1e547ec32851a88b271c14559cdbc984b45a92cc463cb0056f821'
            'eab8112729e838e47a0d79b8378d09eb2ac47fe8cb27d681c91b5bcc9877a867'
            'c34e1a011952adafa7b17c9524f4bef0762434a13c9954fd5862734f61e2d506')

package() {
  for _repo in $_repos; do
    mkdir -p "$pkgdir"/usr/share/swcatalog/{icons/artixlinux-artix-"$_repo"/{48x48,64x64,128x128},xml}
    tar -xzf $_repo-icons-48x48-$pkgver.tar.gz -C "$pkgdir"/usr/share/swcatalog/icons/artixlinux-artix-$_repo/48x48
    tar -xzf $_repo-icons-64x64-$pkgver.tar.gz -C "$pkgdir"/usr/share/swcatalog/icons/artixlinux-artix-$_repo/64x64
    tar -xzf $_repo-icons-128x128-$pkgver.tar.gz -C "$pkgdir"/usr/share/swcatalog/icons/artixlinux-artix-$_repo/128x128
    install -m644 $_repo-$pkgver.xml.gz "$pkgdir"/usr/share/swcatalog/xml/$_repo.xml.gz
  done
}
