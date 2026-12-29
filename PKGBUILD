# Maintainer: Justin Kromlinger <hashworks@archlinux.org>
# Maintainer: Carl Smedstad <carsme@archlinux.org>
# Contributor: Liam Timms <timms5000@gmail.com>
# Contributor: Mark Wagie <mark dot wagie at proton dot me>

pkgname=python-openai
_name=openai-python
pkgver=3.29.0
pkgrel=1
pkgdesc="Python client library for the OpenAI API"
arch=('any')
url="https://github.com/openai/openai-python"
license=('Apache-2.0' 'BSD-3-Clause')
depends=(
  'python'
  'python-anyio'
  'python-h2'
  'python-httpx2'
  'python-jiter'
  'python-pydantic'
  'python-pydantic-core'
  'python-sniffio'
  'python-typing_extensions'
)
makedepends=(
  'git'
  'python-build'
  'python-hatchling'
  'python-installer'
  'python-wheel'
)
checkdepends=(
  'curl'
  'nodejs-lts-krypton'
  'procps-ng'
  'python-dirty-equals'
  'python-griffe'
  'python-aiohttp'
  'python-inline-snapshot'
  'python-nest-asyncio'
  'python-packaging'
  'python-pytest'
  'python-pytest-asyncio'
  'python-pytest-xdist'
  'python-rich'
  'python-botocore'
  'python-trio'
  'python-websockets'
  'unzip'
)
optdepends=(
  'python-aiohttp: Use aiohttp as HTTP backend'
  'python-httpx: Compatibility with legacy custom HTTP clients'
  'python-numpy: Datalib support'
  'python-pandas: Datalib support'
  'python-websockets: Realtime support'
  'python-botocore: AWS Bedrock OpenAI-compatible API support'
)
source=(
  "git+${url}.git#tag=v${pkgver}"
)
b2sums=('e17f732fecae8870db824a7906ae6243a58f8e4ce98f7824af15938a8fd9187984dd09321060f92525d74284f0193a5cda02f7d99f5c71227d08774d57ff241a')

build() {
  cd "${_name}"
  python -m build --wheel --no-isolation --skip-dependency-check
}

check() {
  cd "${_name}"
  python -m installer --destdir=tmp_install dist/*.whl
  local site_packages=$(python -c "import site; print(site.getsitepackages()[0])")
  export PYTHONPATH="$PWD/tmp_install/${site_packages}"

  ./scripts/steady/install

  # Start mock server and make sure it's cleaned up on exit
  trap 'pkill -f "$PWD/scripts/steady/.cache/.*/cmd/steady.ts" || true' EXIT
  ./scripts/mock --daemon

  # Randomly generated mock API key
  export OPENAI_API_KEY=sk-dBAe8c5a9bc4294cca9bed292cd61e0ff9030bB94647adfb
  # websockets >= 16 follows sync redirects; upstream supports < 16.
  # The sync connection deprecation is fixed upstream in https://github.com/openai/openai-python/pull/4359.
  pytest -W ignore::DeprecationWarning:pytest_asyncio.plugin \
    -W 'ignore:connect() must be used as a context manager:DeprecationWarning' \
    --deselect tests/lib/chat/test_completions.py::test_parse_method_in_sync \
    --deselect tests/lib/chat/test_completions_streaming.py::test_stream_method_in_sync \
    --deselect tests/lib/test_assistants.py::test_create_and_run_poll_method_definition_in_sync \
    --deselect tests/lib/test_assistants.py::test_create_and_run_stream_method_definition_in_sync \
    --deselect tests/lib/test_azure_websocket_redirects.py::test_sync_azure_websocket_does_not_follow_redirects \
    --deselect tests/test_client.py::TestAsyncOpenAI::test_copy_build_request \
    --deselect tests/test_client.py::TestOpenAI::test_copy_build_request \
    --deselect tests/test_transform.py::test_base64_file_input
}

package() {
  cd "${_name}"
  python -m installer --destdir="${pkgdir}" dist/*.whl
  install -vDm644 LICENSE -t "${pkgdir}/usr/share/licenses/${pkgname}/"
  install -vDm644 src/openai/_vendor/httpx_aiohttp/LICENSE \
    "${pkgdir}/usr/share/licenses/${pkgname}/httpx-aiohttp-LICENSE"
}
