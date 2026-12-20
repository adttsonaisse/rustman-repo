# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari tarball resmi upstream (rust-man-org/rustman). Tidak build dari source.

pkgbase=rustman-bin
pkgname=('rustman-bin' 'rustman-cli-bin')
_tag=v0.4.1-dev.54
pkgver=0.4.1dev.54
pkgrel=1
arch=('x86_64')
url='https://github.com/rust-man-org/rustman'
license=('MIT')
options=('!strip' '!debug')
noextract=(
  "rustman-${_tag}-linux-x86_64.tar.gz"
  "rustman-cli-${_tag}-x86_64-linux.tar.gz"
)
source=(
  "rustman-${_tag}-linux-x86_64.tar.gz::https://github.com/rust-man-org/rustman/releases/download/${_tag}/rustman-linux-x86_64.tar.gz"
  "rustman-cli-${_tag}-x86_64-linux.tar.gz::https://github.com/rust-man-org/rustman/releases/download/${_tag}/rustman-cli-x86_64-linux.tar.gz"
  "rustman-${_tag}-LICENSE::https://raw.githubusercontent.com/rust-man-org/rustman/${_tag}/LICENSE"
)
sha256sums=(
  '84b7a13dd05cdd5a6307d3c8dd3034ceb4dcceb858569db59ef50398e91b8818'
  '1d705bc608c70fc28fb1dd839b66038addc0ef60937c999118fdd68a33aef61e'
  'db76917f96986f1af108c96de2a8512c569ced7c743551d5abf8748890a3d593'
)

package_rustman-bin() {
  pkgdesc='Free, open-source native API testing desktop app built with Rust and iced (repack dari tarball resmi rustman)'
  provides=('rustman')
  conflicts=('rustman')
  depends=(
    'dbus'
    'gcc-libs'
    'glibc'
    'hicolor-icon-theme'
    'libglvnd'
    'libx11'
    'libxcursor'
    'libxi'
    'libxkbcommon'
    'libxkbcommon-x11'
    'wayland'
    'zlib'
  )
  optdepends=(
    'git: dukungan sinkronisasi Git remote untuk koleksi'
    'vulkan-icd-loader: akselerasi GPU Vulkan untuk rendering wgpu'
    'xdg-desktop-portal: dialog pemilih file natif pada Wayland/desktop modern'
    'rustman-cli-bin: CLI runner untuk menjalankan koleksi Rustman dari terminal'
  )

  cd "$srcdir"

  rm -rf rustman-gui
  mkdir -p rustman-gui
  bsdtar -xf "rustman-${_tag}-linux-x86_64.tar.gz" -C rustman-gui

  local gui_bin
  gui_bin=$(find rustman-gui -type f -name 'rustman' | head -n1)
  if [[ -z "$gui_bin" ]]; then
    echo 'Binary rustman tidak ditemukan setelah ekstraksi tarball' >&2
    return 1
  fi
  local gui_dir
  gui_dir=$(dirname "$gui_bin")

  install -Dm755 "$gui_bin" "$pkgdir/usr/bin/rustman"

  local app_id='io.github.animeshchaudhri.rustman'
  if [[ -f "$gui_dir/${app_id}.desktop" ]]; then
    install -Dm644 "$gui_dir/${app_id}.desktop" "$pkgdir/usr/share/applications/${app_id}.desktop"
  else
    install -Dm644 /dev/stdin "$pkgdir/usr/share/applications/${app_id}.desktop" <<EOF
[Desktop Entry]
Type=Application
Name=Rustman
GenericName=API Client
Comment=Native API testing tool built with Rust and iced
Exec=rustman %U
TryExec=rustman
Icon=${app_id}
Terminal=false
Categories=Development;
Keywords=API;REST;HTTP;WebSocket;testing;client;curl;
StartupNotify=true
StartupWMClass=${app_id}
EOF
  fi

  if [[ -f "$gui_dir/icon.png" ]]; then
    install -Dm644 "$gui_dir/icon.png" "$pkgdir/usr/share/icons/hicolor/256x256/apps/${app_id}.png"
    install -d "$pkgdir/usr/share/pixmaps"
    ln -sfn "/usr/share/icons/hicolor/256x256/apps/${app_id}.png" "$pkgdir/usr/share/pixmaps/${app_id}.png"
  fi

  install -Dm644 "rustman-${_tag}-LICENSE" "$pkgdir/usr/share/licenses/rustman-bin/LICENSE"
}

package_rustman-cli-bin() {
  pkgdesc='Command line collection runner for Rustman (repack dari tarball resmi rustman-cli)'
  provides=('rustman-cli')
  conflicts=('rustman-cli')
  depends=(
    'gcc-libs'
    'glibc'
  )

  cd "$srcdir"

  rm -rf rustman-cli-extract
  mkdir -p rustman-cli-extract
  bsdtar -xf "rustman-cli-${_tag}-x86_64-linux.tar.gz" -C rustman-cli-extract

  local cli_bin
  cli_bin=$(find rustman-cli-extract -type f -name 'rustman-cli' | head -n1)
  if [[ -z "$cli_bin" ]]; then
    echo 'Binary rustman-cli tidak ditemukan setelah ekstraksi tarball' >&2
    return 1
  fi

  install -Dm755 "$cli_bin" "$pkgdir/usr/bin/rustman-cli"
  install -Dm644 "rustman-${_tag}-LICENSE" "$pkgdir/usr/share/licenses/rustman-cli-bin/LICENSE"
}
