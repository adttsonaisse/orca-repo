# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream. Tidak memakai debtap dan tidak build dari source.

pkgname=orca-ide-bin
pkgver=1.4.294
pkgrel=1
pkgdesc='Orca IDE — run a fleet of coding agents from desktop, mobile, and remote runtime (repack dari .deb resmi Orca)'
arch=('x86_64')
url='https://github.com/stablyai/orca'
license=('MIT')
provides=('orca-ide')
conflicts=('orca-ide')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'gtk3'
  'hicolor-icon-theme'
  'libnotify'
  'libsecret'
  'libxss'
  'libxtst'
  'mesa'
  'nss'
  'python'
  'util-linux-libs'
  'xdg-utils'
)
optdepends=(
  'git: integrasi Git dan worktree'
  'libappindicator-gtk3: dukungan ikon system tray'
  'python-gobject: dukungan Orca Computer Use (AT-SPI)'
  'xdotool: otomasi input X11 untuk Orca Computer Use'
  'xclip: dukungan clipboard X11'
  'xorg-server-xvfb: virtual display Xvfb untuk orca-ide serve headless'
)
options=('!strip' '!debug')
noextract=("orca-ide_${pkgver}_amd64.deb")
source=(
  "orca-ide_${pkgver}_amd64.deb::https://github.com/stablyai/orca/releases/download/v${pkgver}/orca-ide_${pkgver}_amd64.deb"
  "${pkgname}-${pkgver}-LICENSE::https://raw.githubusercontent.com/stablyai/orca/v${pkgver}/LICENSE"
)
sha256sums=(
  '7069c3ee58898882fab3e432d1cb258b58569549c80908f4fb517f1a2dd5bf21'
  'ff1b611f80580d49f4b97e93a97b24eb050b0671b26b8afe16341fab699112f3'
)

_deb="orca-ide_${pkgver}_amd64.deb"

prepare() {
  cd "$srcdir"

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.*
  bsdtar -xf "$_deb"
}

package() {
  cd "$srcdir"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Isi data.tar.* langsung dipindahkan ke pkgdir
  bsdtar -xf data.tar.* -C "$pkgdir"

  # Semua direktori bisa dibaca/dilalui
  find "$pkgdir" -type d -exec chmod 755 {} +

  # File yang di .deb memang ber-execute bit: pertahankan execute bit-nya
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +

  # Shared library & native Node addon ikut perlu +x supaya dlopen bekerja
  find "$pkgdir" -type f \( -name '*.so' -o -name '*.so.*' -o -name '*.node' \) -exec chmod a+x {} +

  # .desktop dan aset data tidak boleh executable
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.json' -o -name '*.ico' -o -name '*.html' -o -name '*.dat' -o -name '*.pak' -o -name '*.yml' -o -name '*.txt' -o -name '*.xml' \) -exec chmod 644 {} +

  # Hilangkan write bit untuk group/other pada non-symlink
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  find "$pkgdir/opt" -maxdepth 2 -type f -name 'chrome-sandbox' -exec chmod 755 {} + 2>/dev/null || true

  # Entry point di /usr/bin wajib executable
  if [[ -d "$pkgdir/usr/bin" ]]; then
    find "$pkgdir/usr/bin" -type f -exec chmod 755 {} +
  fi

  # Pastikan binary Electron orca-ide di /opt executable
  local candidate
  for candidate in "$pkgdir/opt/Orca/orca-ide" "$pkgdir/opt/orca-ide/orca-ide" "$pkgdir/opt/orca/orca-ide"; do
    if [[ -f "$candidate" ]]; then
      chmod 755 "$candidate"
    fi
  done

  # Upstream .deb mendaftarkan /usr/bin/orca-ide lewat postinst ke shim resources/bin/orca-ide.
  # Jangan pernah membuat /usr/bin/orca agar tidak bentrok dengan extra/orca (GNOME Screen Reader).
  local target_path=""
  for candidate in \
    "$pkgdir/opt/Orca/resources/bin/orca-ide" \
    "$pkgdir/opt/orca-ide/resources/bin/orca-ide" \
    "$pkgdir/opt/orca/resources/bin/orca-ide"; do
    if [[ -f "$candidate" ]]; then
      chmod 755 "$candidate"
      target_path="${candidate#"$pkgdir"}"
      break
    fi
  done

  if [[ -z "$target_path" ]]; then
    local desktop
    desktop=$(find "$pkgdir/usr/share/applications" -maxdepth 1 -name '*.desktop' -print -quit 2>/dev/null || true)
    if [[ -n "$desktop" ]]; then
      target_path=$(sed -n 's/^Exec=//p' "$desktop" | head -n1 | sed -E 's/^"([^"]+)".*/\1/; s/^([^ ]+).*/\1/')
    fi
  fi

  if [[ -z "$target_path" || ! -e "$pkgdir$target_path" ]]; then
    echo 'Shim atau binary orca-ide tidak ditemukan di dalam paket' >&2
    return 1
  fi

  chmod 755 "$pkgdir$target_path"
  mkdir -p "$pkgdir/usr/bin"
  ln -sfn "$target_path" "$pkgdir/usr/bin/orca-ide"

  # Pasang lisensi MIT upstream
  install -Dm644 "${pkgname}-${pkgver}-LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
