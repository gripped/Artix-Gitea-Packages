# Maintainer: George Rawlinson <grawlinson@archlinux.org>
# Contributor: Levente Polyak <anthraxx[at]archlinux[dot]org>
# Contributor: Daniel M. Capella <polyzen@archlinux.org>

pkgname=python-sphinx-autodoc-typehints
pkgver=3.17.13
pkgrel=1
pkgdesc='Type hints support for the Sphinx autodoc extension'
arch=(any)
url=https://github.com/tox-dev/sphinx-autodoc-typehints
license=(MIT)
depends=(
  python
  python-sphinx
)
makedepends=(
  git
  python-build
  python-hatch-vcs
  python-hatch-fancy-pypi-readme
  python-hatchling
  python-installer
  python-python-sbom
  python-python-sbom-backend
)
checkdepends=(
  python-pytest
  python-sphobjinv
  python-typing_extensions
  python-annotated-doc
  python-pydantic
  python-numpydoc
  python-sphinx-design
)
source=("$pkgname::git+$url.git#tag=$pkgver")
sha512sums=('078435f23ee2660a61a1643414b5ad263e449a1ea63352feab885a4ee225d6018137f56d79b271316036a7e195995f6e399cec0b18559bf448d4820bc819c389')
b2sums=('775f67043a73671aec423891b87ce3c59c2f6b27f102cb24fe38bcffcd3f4c28ee327dfd666c8ab030ce0d10a787641f96935eb73ae9094e75d7410ec2912fc9')

build() {
  cd "$pkgname"

  python -m build --wheel --no-isolation
}

check() {
  cd "$pkgname"

  # temporary install
  python -m installer --destdir="$(pwd)/tmp" dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PYTHONPATH="$(pwd)/tmp/$site_packages"

  local pytest_options=(
    -vv
    --deselect tests/test_live_example.py::test_live_example_picker_variant_matches_a_build_with_that_conf["fully qualified"]
    --deselect tests/test_live_example.py::test_live_example_picker_variant_matches_a_build_with_that_conf["defaults"]
    --deselect tests/test_live_example.py::test_live_example_picker_variant_matches_a_build_with_that_conf["no return type"]
    --deselect tests/test_live_example.py::test_live_example_picker_variant_matches_a_build_with_that_conf["return type in the return text"]
    --deselect tests/test_live_example.py::test_live_example_picker_variant_matches_a_build_with_that_conf["three options"]
    --deselect tests/_render/test_intersphinx.py::test_mapped_name_picks_the_class_role_whatever_the_hash_seed["seed-0"]
    --deselect tests/_render/test_intersphinx.py::test_mapped_name_picks_the_class_role_whatever_the_hash_seed["seed-2"]
    --deselect tests/test_live_example.py::test_live_example_shows["conf"]
    --deselect tests/test_live_example.py::test_live_example_shows["source"]
    --deselect tests/test_live_example.py::test_live_example_shows["rendered default"]
    --deselect tests/test_live_example.py::test_live_example_shows["rendered type"]
    --deselect tests/test_live_example.py::test_live_example_tab_order
    --deselect tests/test_live_example.py::test_live_example_builtin_tab_renders_without_the_extension
    --deselect tests/test_live_example.py::test_live_example_links_through_the_parent_inventory
    --deselect tests/test_live_example.py::test_live_example_shows_why_the_builtin_build_fails
    --deselect tests/test_live_example.py::test_live_example_reuses_the_cached_render
  )
  pytest "${pytest_options[@]}"
}

package() {
  cd "$pkgname"

  python -m installer --destdir="$pkgdir" dist/*.whl

  # documentation
  install -vDm644 -t "$pkgdir/usr/share/doc/$pkgname" README.md

  # license
  install -vDm644 -t "$pkgdir/usr/share/licenses/$pkgname" LICENSE
}
