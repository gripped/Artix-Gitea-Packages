# Maintainer: BlackEagle < ike DOT devolder AT gmail DOT com >
# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Contributor: Martin Striz < ms AT martinstriz DOT cz >
# Contributor: Jarek Sedlacek <jareksedlacek@gmail.com>

pkgbase=php-mongodb
pkgname=(php-mongodb php-legacy-mongodb)
pkgver=2.5.11
pkgrel=1
pkgdesc="MongoDB driver for PHP"
arch=("x86_64")
url="https://pecl.php.net/package/mongodb"
license=("Apache-2.0")
makedepends=('git' 'php-legacy' 'php' 're2c')
source=(
	"git+https://github.com/mongodb/mongo-php-driver.git#tag=$pkgver"
	"git+https://github.com/mongodb/mongo-c-driver.git#tag=2.5.10"
	"git+https://github.com/mongodb/libmongocrypt.git#tag=1.21.3"
	"mongodb.ini"
)
sha512sums=('f9e9890c889118051183900369d121ae9540cffd78b1faac1a740cd886fc3493b09cbfccc5e10af9124f07baa5972191961a11d65652ab53192276c8ac81ebca'
            '1806d8679e9a8ca85f9358c44609466abf031580f9e10e550d4f9505efe4906c07a8771c90e7aeef2b7f9e264db1d80d2093077701464868292b3309268f39c3'
            'de69e36ea4430727fed43f004c142dc650a323065abb1cbe00641bb1fc4aff2e3769801e35925a6afedda0c0323c8bf2f4a26dbe71f9f2e35480badf0195acd0'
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
