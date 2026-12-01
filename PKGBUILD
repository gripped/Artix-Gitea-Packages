
pkgname=python-django-q2
pkgver=1.11.0
pkgrel=1
pkgdesc='A multiprocessing distributed task queue for Django'
arch=(any)
url=https://github.com/django-q2/django-q2
license=(MIT)
depends=(python-django python-django-picklefield)
makedepends=(git python-build python-installer python-uv-build)
conflicts=(python-django-q)
replaces=(python-django-q)
provides=(python-django-q)
# checkdepends=(python-pytest python-pytest-django)
optdepends=(
  'python-blessed: Display the statistics in the terminal'
  'python-croniter: Schedule tasks with cron expressions'
  'python-setproctitle: customize the proctitle'
  'python-hiredis: redis support'
  'python-boto3: Amazon Simple Queue Service message queue support'
  'python-psutil: resource usage limit support'
  'python-pymongo: MongoDB as a message broker support'
)
source=("git+${url}.git#tag=v$pkgver")
sha256sums=('3e80dbb8fbd8c0bb43b3ef3cdbffc2983a20db53ca2c34173ffe6a3656b66dec')

prepare() {
  cd django-q2
  # The upstream cap excludes Arch's uv_build 0.13.
  sed -i 's/uv_build>=0\.10\.7,<=0\.12\.1/uv_build>=0.10.7/' pyproject.toml
}

build() {
  cd django-q2
  python -m build --wheel --no-isolation
}

# check() {
# requires python-django-redis and a running redis server
#   cd django-q2
#   pytest -vs .
# }

package() {
  cd django-q2
  python -m installer --destdir="${pkgdir}" dist/*.whl
  install -Dm 644 LICENSE -t "${pkgdir}"/usr/share/licenses/${pkgname}/
}
