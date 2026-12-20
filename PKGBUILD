# Maintainer: BlackEagle < ike DOT devolder AT gmail DOT com >
# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Martin Striz < ms AT martinstriz DOT cz >
# Contributor: Jarek Sedlacek <jareksedlacek@gmail.com>

pkgbase=php-mongodb
pkgname=(php-mongodb php-legacy-mongodb)
pkgver=2.6.0
pkgrel=1
pkgdesc="MongoDB driver for PHP"
arch=("x86_64")
url="https://pecl.php.net/package/mongodb"
license=("Apache-2.0")
makedepends=('git' 'php-legacy' 'php' 're2c')
source=(
	"git+https://github.com/mongodb/mongo-php-driver.git#tag=$pkgver"
	"git+https://github.com/mongodb/mongo-c-driver.git"
	"git+https://github.com/mongodb/libmongocrypt.git"
	"mongodb.ini"
)
sha512sums=('4d223cd91c53c9738ef1c075fbddb04101c8f776be55f84db0ccba6bf2876b976df4547963962a5a4d575b489816a5314d5292c47abb9d87272b173fb5ca9719'
            'SKIP'
            'SKIP'
            '47b167ab4d761f4cf8351fef14e46c714dacae6d9a1b6d281bb87129499ee520f55f35f47c16b55ea2ecf41c67aad12439a99d3363d381b2511659b01f0b6ef0')

prepare() {
    cd mongo-php-driver
    git submodule init src/libmongoc src/libmongocrypt
    git config submodule.src/libmongoc.url "$srcdir/mongo-c-driver"
    git config submodule.src/libmongocrypt.url "$srcdir/libmongocrypt"
    git -c protocol.file.allow=always submodule update src/libmongoc src/libmongocrypt
    cp -a "$srcdir/mongo-php-driver" "$srcdir/mongo-php-driver-legacy"
}

build() {
    cd "$srcdir/mongo-php-driver"
    phpize
    ./configure --prefix=/usr

    cd "$srcdir/mongo-php-driver-legacy"
    phpize-legacy
    ./configure --prefix=/usr
}

package_php-mongodb() {
    pkgdesc="MongoDB driver for PHP"
    depends=('php')
    backup=("etc/php/conf.d/mongodb.ini")
    cd mongo-php-driver
    make INSTALL_ROOT="$pkgdir" install
    install -Dm644 "$srcdir/mongodb.ini" "$pkgdir/etc/php/conf.d/mongodb.ini"
}

package_php-legacy-mongodb() {
    pkgdesc="MongoDB driver for PHP Legacy"
    depends=('php-legacy')
    backup=("etc/php-legacy/conf.d/mongodb.ini")
    cd mongo-php-driver-legacy
    make INSTALL_ROOT="$pkgdir" install
    install -Dm644 "$srcdir/mongodb.ini" "$pkgdir/etc/php-legacy/conf.d/mongodb.ini"
}
