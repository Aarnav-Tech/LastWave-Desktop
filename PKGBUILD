
pkgname=lastwave-desktop-bin
pkgver=3.0.0
pkgrel=1
pkgdesc="Simple Desktop YouTube Music client with Bit-Perfect playback, Automix, Lossless addons & advanced audiophile features"
arch=('x86_64' 'aarch64')
url="https://github.com/Clash-Projects/LastWave-Desktop"
license=('MIT')
depends=('webkit2gtk-4.1' 'mpv' 'libappindicator-gtk3')

source_x86_64=("https://github.com/Clash-Projects/LastWave-Desktop/releases/download/v${pkgver}/LastWave_${pkgver}_amd64.deb")
source_aarch64=("https://github.com/Clash-Projects/LastWave-Desktop/releases/download/v${pkgver}/LastWave_${pkgver}_arm64.deb")

sha256sums_x86_64=('EF286E07B4DB850DED75E8ECEE0156B8F4E4F10760B7B9D8564AA6F463464B79')
sha256sums_aarch64=('CF5AB284F37BBD1D0A1DCCADCD95E88E5CC83F1E244813242AEBA61E01E81BDC')

package() {
  tar -xf data.tar.gz -C "${pkgdir}"
  install -Dm644 "$srcdir/LICENSE" \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
