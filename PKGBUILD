# Maintainer: Jelle van der Waa <jelle@vdwaa.nl>
# Contributor: Joost Bremmer <toost dot b at gmail dot com>

pkgname=timew
pkgver=1.10.0
pkgrel=1
pkgdesc="Timewarrior, A command line time tracking application"
arch=('x86_64')
url="https://timewarrior.net/"
license=('MIT')
makedepends=('cmake' 'gcc-libs' 'asciidoctor')
optdepends=('task: Taskwarrior integration'
            'python: Holiday refresh script')
install=$pkgname.install
source=("https://github.com/GothenburgBitFactory/timewarrior/releases/download/v${pkgver}/timew-${pkgver}.tar.gz"
         https://github.com/GothenburgBitFactory/libshared/commit/98cf8096a2af2bf42f467294956fef04500c8ba8.patch)
sha256sums=('a9c9966cfd9fed6c4d4895dc2de530902e736608f4033799af4fe06edf0dd438'
            '0ae6c4e8641553f14d18d445a95a4af950a039350f0cab14b76b7a49e89351b4')

prepare() {
    patch -d $pkgname-$pkgver/src/libshared -p1 < 98cf8096a2af2bf42f467294956fef04500c8ba8.patch # Don't install libshared
}

build() {
    cd "${pkgname}-${pkgver}"
    cmake -DCMAKE_BUILD_TYPE=None -DCMAKE_INSTALL_PREFIX=/usr .
    make
}


package() {
    cd "${pkgname}-${pkgver}"

    make DESTDIR="${pkgdir}" install

    # Install the refresh holiday scripts in /usr/bin/ for user convenience.
    chmod 755 "${pkgdir}"/usr/share/doc/timew/holidays/refresh
    ln -s /usr/share/doc/timew/holidays/refresh "${pkgdir}"/usr/bin/timew-refresh-holidays

    install -Dm 644 completion/timew-completion.bash "${pkgdir}/usr/share/bash-completion/completions/timew"
    install -Dm 644 completion/timew.zsh "${pkgdir}/usr/share/zsh/site-functions/_timew"
    install -Dm 644 completion/timew.fish "${pkgdir}/usr/share/fish/vendor_completions.d/timew.fish"

    install -Dm 644 LICENSE -t "${pkgdir}/usr/share/licenses/${pkgname}"
}
