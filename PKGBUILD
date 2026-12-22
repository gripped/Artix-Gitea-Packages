# Maintainer: Cory Sanin <corysanin@artixlinux.org>
# Contributor: Cory Sanin <corysanin@artixlinux.org>

pkgname=artixlinux-appstream-data
pkgver=20261220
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
sha256sums=('565c4a928ce141ad632e2f72d899afcdb389384a8a5fe0b823697eec5665629e'
            '7989bb311baa38ef545250282aa065d23281c46dfb8faabe4c653487bdbded5c'
            '7989bb311baa38ef545250282aa065d23281c46dfb8faabe4c653487bdbded5c'
            '7989bb311baa38ef545250282aa065d23281c46dfb8faabe4c653487bdbded5c'
            '00cc4d761b9521031e9959da0b0b639c18d864db6a6a3b85c8fd302c17bb397c'
            '3373a5664ea473a03abde59f82f65e795b289066cec20cfc0d2fc571ef422b20'
            'cfe532102dfb0b84bb766ecd16c2c9fa06159cb07fb25509ad4b9e62eff888be'
            '681b1bc223e6325124e3f2a89ea20052da1703e66b8519d082ef2dae8fca3d70'
            '9f752e7b3d0eb49dd25b44cf8e911b91c7674b2ee7d2937190ef7b25de4fe68c'
            '3fa2bc20c2f8a2d7e5fd6ac05d954fc80fa0a65ad1f9524951dfb98ce4a32f29'
            '646ec724835941353b84c71d8912a8db90aa223405ee1239b90b771b631fe15a'
            '031a37a6e6fa8c0b259f7971c4cfb3e766b6b26492ffe087867b571a5d8b19cf'
            '344a8a12c75144ab9ea0780234879b9565bdcef86b976d297720b4540f5068e7'
            '22cf187dac72fd2ec4422c8b48245d095464ad2d6cc3df365ede324560320633'
            'bf0aca002e9b1a1c5684322dd811db1e063408252b37405aedc9d79f60f4d1c6'
            'd83e726ca87709ca94144c9cf4a3022319d138818d2ff314ca4cdecf0698cc15')

package() {
  for _repo in $_repos; do
    mkdir -p "$pkgdir"/usr/share/swcatalog/{icons/artixlinux-artix-"$_repo"/{48x48,64x64,128x128},xml}
    tar -xzf $_repo-icons-48x48-$pkgver.tar.gz -C "$pkgdir"/usr/share/swcatalog/icons/artixlinux-artix-$_repo/48x48
    tar -xzf $_repo-icons-64x64-$pkgver.tar.gz -C "$pkgdir"/usr/share/swcatalog/icons/artixlinux-artix-$_repo/64x64
    tar -xzf $_repo-icons-128x128-$pkgver.tar.gz -C "$pkgdir"/usr/share/swcatalog/icons/artixlinux-artix-$_repo/128x128
    install -m644 $_repo-$pkgver.xml.gz "$pkgdir"/usr/share/swcatalog/xml/$_repo.xml.gz
  done
}
