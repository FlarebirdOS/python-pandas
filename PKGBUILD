pkgname=python-pandas
pkgver=2.3.1
pkgrel=1
pkgdesc="High-performance, easy-to-use data structures and data analysis tools for Python"
arch=('x86_64')
url="https://pandas.pydata.org/"
license=('BSD-3-Clause')
depends=(
    'python-numpy'
    'python-dateutil'
    'python-pytz'
)
makedepends=(
    'git'
    'python-cython'
    'python-build'
    'python-installer'
    'python-meson-python'
    'python-versioneer'
)
source=(git+ssh://git@github.com/pandas-dev/pandas#tag=v${pkgver})
sha256sums=(e015ac83d62dd45c1e665772e76dd1cedf38a4f5e08fa1d9af385b2faece41af)

build() {
    cd ${pkgname#*-}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
