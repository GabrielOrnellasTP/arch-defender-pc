# Maintainer: Gabriel <fut3b0l.g4br1el>
pkgname=arch-defender-pc
pkgver=5.3
pkgrel=1
conflicts=('arch-defender-server')
replaces=('arch-defender-server')
pkgdesc="Security and integrity monitoring daemon for Arch Linux servers (v0.5.2 SERVER_EDITION)"
arch=("any")
url="https://localhost/arch-defender"
license=("MIT")
depends=("bash" "iproute2" "coreutils" "findutils" "gawk" "systemd")
optdepends=("audit: real-time kernel syscall and file auditing" "clamav: signature malware scanning")
backup=("etc/arch-defender.conf")
install="arch-defender.install"
source=("arch-defender" "arch-defender.conf" "arch-defender.service" "LICENSE")
sha256sums=('3be592420a9311e8e8e5c579c819cb820aa5f10432a341808d3c169948ce559e'
            'de82dab0527277383a8641c0158bab29345bac89ba4d9eae16823ce469430aae'
            '754f2209792d2ce768a0dfd6109c908cd77d6c2006735209fd728da75344eb03'
            '5077f791bde996a83720e8ee9703672cb7e1dea411714d9f8ff21439bc970df9')

package() {
    install -Dm755 "$srcdir/arch-defender" "$pkgdir/usr/local/bin/arch-defender"
    install -Dm644 "$srcdir/arch-defender.conf" "$pkgdir/etc/arch-defender.conf"
    install -Dm644 "$srcdir/arch-defender.service" "$pkgdir/usr/lib/systemd/system/arch-defender.service"
    install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
    install -dm700 "$pkgdir/var/lib/arch-defender/state"
    install -dm700 "$pkgdir/var/lib/arch-defender/quarantine"
}
