pkgname=signon-plugin-oauth2
pkgver=0.25
pkgrel=1
pkgdesc="OAuth 2 plugin for signon"
arch=('x86_64')
url="https://gitlab.com/accounts-sso/signon-plugin-oauth2"
license=('LGPL-2.1-or-later')
depends=(
    'gcc-libs'
    'glibc'
    'qt6-qtbase'
    'signond'
)
makedepends=('git')
source=(git+https://gitlab.com/nicolasfella/signon-plugin-oauth2#commit=fab698862466994a8fdc9aa335c87b4f05430ce6)
sha256sums=(2b9008b296b0c26f921a57eda42d86e2bc8435716da354abcda407f485f06759)

prepare() {
    cd ${pkgname}

    # Do not install tests and example
    echo 'INSTALLS =' >>tests/tests.pro
    echo 'INSTALLS =' >>example/example.pro
}

build() {
    cd ${pkgname}

    qmake6 PREFIX=/usr LIBDIR=/usr/lib64

    make
}

package() {
    cd ${pkgname}

    make INSTALL_ROOT=${pkgdir} install
}
