# Maintainer: baldric <jamesdanielsouth [at] gmail [dot] com>

pkgname=ttf-binary-clock-mono
pkgver=0.0.3
pkgrel=1
pkgdesc='A family of monospace fonts that represent numbers as columns of dots in base 2'
arch=('any')
url='https://github.com/jamessouth/binary-clock-mono'
license=('OFL-1.1')
source=("${pkgname}-${pkgver}.tar.gz::${url}/releases/download/v${pkgver}/ttf-binary-clock-mono-${pkgver}.tar.gz")
b2sums=('f')
package() {
  install -Dm644 "${srcdir}"/ttf/*.ttf -t "${pkgdir}/usr/share/fonts/TTF/"
  install -Dm644 "${srcdir}/LICENSE" -t "${pkgdir}/usr/share/licenses/${pkgname}/"
}

