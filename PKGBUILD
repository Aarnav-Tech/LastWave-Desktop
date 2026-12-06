pkgname=lastwave-desktop-bin
pkgver=3.0.0
pkgrel=1
pkgdesc="Simple Desktop YouTube Music client with Bit-Perfect playback, Automix, Lossless addons & advanced audiophile features"
arch=('x86_64' 'aarch64')
url="https://github.com/Clash-Projects/LastWave-Desktop"
license=('MIT')
depends=('webkit2gtk-4.1' 'mpv' 'libappindicator-gtk3')
source_x86_64=("https://github.com/Clash-Projects/LastWave-Desktop/releases/download/v${pkgver}/lastwave_${pkgver}_amd64.deb")
source_aarch64=("https://github.com/Clash-Projects/LastWave-Desktop/releases/download/v${pkgver}/lastwave_${pkgver}_arm64.deb")
sha256sums_x86_64=('SKIP')
sha256sums_aarch64=('SKIP')

package() {
  tar -xf data.tar.* -C "${pkgdir}"
}
