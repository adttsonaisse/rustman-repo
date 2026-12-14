# rustman-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`rustman-bin`** (aplikasi desktop) dan **`rustman-cli-bin`** (CLI runner), hasil repack dari tarball Linux `x86_64` resmi [rust-man-org/rustman](https://github.com/rust-man-org/rustman).

Paket ini dibuat dengan mengekstrak langsung tarball resmi `rustman-linux-x86_64.tar.gz` dan `rustman-cli-x86_64-linux.tar.gz` menjadi `.pkg.tar.zst` tanpa kompilasi ulang, lengkap dengan binary `/usr/bin/rustman` (`/usr/bin/rustman-cli`), file `.desktop` (`io.github.animeshchaudhri.rustman.desktop`), ikon hicolor + pixmaps, serta lisensi MIT upstream.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish rustman-repo -> Run workflow**):

1. cek rilis terbaru upstream lewat GitHub API (`releases/latest`);
2. kalau versinya berubah (atau asset/DB belum terbit), perbarui `_tag`, `pkgver`, dan `sha256sums` di `PKGBUILD`;
3. build di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[rustman-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/rustman-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

Untuk aplikasi desktop:

```bash
sudo pacman -Syu rustman-bin
```

Atau sekalian dengan CLI runner-nya:

```bash
sudo pacman -Syu rustman-bin rustman-cli-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
rustman
```

Atau lewat menu aplikasi (`Rustman`), serta `rustman-cli` dari terminal jika `rustman-cli-bin` ikut dipasang.

Paket ini hanya tersedia untuk arsitektur `x86_64`.

## Update

Workflow terjadwal otomatis mengecek rilis baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
