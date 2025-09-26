pkgname=python-pyparsing
pkgver=3.2.5
pkgrel=1
pkgdesc="General parsing module for Python"
arch=('x86_64')
url="https://github.com/pyparsing/pyparsing"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
)
source=(https://github.com/pyparsing/pyparsing/releases/download/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(2df8d5b7b2802ef88e8d016a2eb9c7aeaa923529cd251ed0fe4608275d4105b6)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build -nw
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
