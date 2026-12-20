# Maintainer: Pierre Schmitz <pierre@archlinux.de>

pkgbase=php-apcu
pkgname=('php-apcu' 'php-legacy-apcu')
pkgver=5.2.0
pkgrel=1
arch=('x86_64')
pkgdesc='A userland caching module for PHP'
url='https://github.com/krakjoe/apcu'
makedepends=('php' 'php-legacy')
license=('PHP-3.01')
source=("$pkgbase-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz"
        'apcu.ini')
sha256sums=('e01d1d9398dfd3e156b8bde36da054711734ab8ee04e1bac9bdb84bf153c3a5c'
            '18b2d904848b185bdc7c0c6a5f7c82ec809e9ed3f137cd6d3420160f4756630f')

prepare() {
	cd "$srcdir/apcu-$pkgver"

	cp -a "$srcdir/apcu-$pkgver" "$srcdir/apcu-legacy-$pkgver"
}

build() {
	cd "$srcdir/apcu-$pkgver"
	phpize
	./configure --prefix=/usr
	make

	cd "$srcdir/apcu-legacy-$pkgver"
	phpize-legacy
	./configure --prefix=/usr
	make
}

check() {
	export REPORT_EXIT_STATUS=1
	export NO_INTERACTION=1
	export SKIP_ONLINE_TESTS=1
	export SKIP_SLOW_TESTS=1

	for dir in "$srcdir/apcu"{,-legacy}-$pkgver; do
		pushd "$dir"
		make test
		popd
	done
}

package_php-apcu() {
	depends=('php')
	backup=('etc/php/conf.d/apcu.ini')

	cd "$srcdir/apcu-$pkgver"

	make INSTALL_ROOT="$pkgdir" install

	install -D -m644 "$srcdir/apcu.ini" "$pkgdir/etc/php/conf.d/apcu.ini"
	install -D -m644 apc.php "$pkgdir/usr/share/webapps/php-apcu/apc.php"
	install -D -m644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE NOTICE
}

package_php-legacy-apcu() {
	depends=('php-legacy')
	backup=('etc/php-legacy/conf.d/apcu.ini')

	cd "$srcdir/apcu-legacy-$pkgver"

	make INSTALL_ROOT="$pkgdir" install

	install -D -m644 "$srcdir/apcu.ini" "$pkgdir/etc/php-legacy/conf.d/apcu.ini"
	install -D -m644 apc.php "$pkgdir/usr/share/webapps/php-legacy-apcu/apc.php"
	install -D -m644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE NOTICE
}
