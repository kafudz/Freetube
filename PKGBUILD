# PKGBUILD for the local FreeTube build with the SABR / HTTP 403 fixes.
#
# Source is this repo (kafudz/Freetube) at the pinned commit below; its
# code is identical to the ~/Downloads/Opencode/FreeTube-development
# checkout those fixes were developed in. Electron 45.6.0 is bundled
# (Arch has no electron45 package yet), so this does not use the system
# Electron like the AUR `freetube` package.
#
# Do NOT run makepkg in the repo root (its src/ is the project source).
# Copy PKGBUILD to a clean directory first, then run: makepkg -si

pkgname=freetube-local
_appname=freetube
pkgver=0.26.3
pkgrel=4
pkgdesc='A private YouTube client (local build with SABR and direct-format fixes)'
arch=('x86_64')
url='https://github.com/kafudz/Freetube'
license=('AGPL-3.0-or-later')
depends=('gtk3' 'nss' 'libnotify' 'libxss' 'libxtst' 'xdg-utils' 'at-spi2-core' 'libsecret' 'alsa-lib' 'libxkbcommon' 'mesa')
makedepends=('git' 'nodejs' 'pnpm' 'python')
provides=("$_appname")
conflicts=("$_appname" 'freetube-bin' 'freetube-git')
options=('!strip' '!debug' '!lto' '!emptydirs')
source=("git+https://github.com/kafudz/Freetube.git#commit=2d503cd1aa3f88530a0a45ce12b4b1fdccdd1cf6")
sha256sums=('SKIP')

prepare() {
  cd "$srcdir/Freetube"

  export PNPM_HOME="$srcdir/.pnpm-home"
  pnpm config set store-dir "$srcdir/.pnpm-store" --location project >/dev/null 2>&1 || true
  pnpm install --frozen-lockfile
}

build() {
  cd "$srcdir/Freetube"

  export ELECTRON_CACHE="$srcdir/.electron-cache"
  export ELECTRON_BUILDER_CACHE="$srcdir/.electron-builder-cache"
  export NODE_ENV=production

  pnpm run pack

  node --input-type=module -e "
    import { Arch, build, Platform } from 'electron-builder'
    import config from './_scripts/ebuilder.config.mjs'

    await build({
      targets: Platform.LINUX.createTarget(['dir'], Arch.x64),
      config: { ...config, linux: { ...config.linux, target: ['dir'] } },
      publish: 'never'
    })
  "
}

package() {
  cd "$srcdir/Freetube"

  install -d "$pkgdir/usr/lib/$_appname" "$pkgdir/usr/bin"
  cp -a build/linux-unpacked/. "$pkgdir/usr/lib/$_appname/"
  chmod 4755 "$pkgdir/usr/lib/$_appname/chrome-sandbox"
  ln -s "/usr/lib/$_appname/$_appname" "$pkgdir/usr/bin/$_appname"

  install -Dm644 _icons/icon.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/$_appname.svg"
  install -Dm644 _icons/iconColor.png "$pkgdir/usr/share/icons/hicolor/256x256/apps/$_appname.png"

  cat > "$srcdir/$_appname.desktop" <<DESKTOP
[Desktop Entry]
Name=FreeTube
Comment=A private YouTube client
Exec=$_appname %U
Terminal=false
Type=Application
Icon=$_appname
StartupWMClass=FreeTube
Categories=AudioVideo;Video;Player;Feed;Network;
MimeType=x-scheme-handler/freetube;
DESKTOP
  install -Dm644 "$srcdir/$_appname.desktop" "$pkgdir/usr/share/applications/$_appname.desktop"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
