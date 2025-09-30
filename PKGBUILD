pkgname=libraqm
pkgver=0.10.3
pkgrel=1
pkgdesc="A library that encapsulates the logic for complex text layout"
arch=('x86_64')
url="https://github.com/HOST-Oman/libraqm/"
license=('MIT')
depends=(
    'freetype2'
    'fribidi'
    'glibc'
    'harfbuzz'
)
makedepends=(
    'git'
    'gtk-doc'
    'meson'
)
source=(git+ssh://git@github.com/HOST-Oman/libraqm#tag=v${pkgver})
sha256sums=(c7cb864437cce83cfd00d8309027c0b1a908506c260bce234310d2df57042d80)

build() {
    cd ${pkgname}

    local meson_args=(
        -D docs=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
