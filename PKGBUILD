pkgname=python-pandas
pkgver=2.3.3
pkgrel=2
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
sha256sums=(f1f3717c1c89eacb247c7f36e460f628cfc7d34e1e38116fee1c9cdd1afdce02)

build() {
    cd ${pkgname#*-}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
