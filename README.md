# Portofolio — Muhammad Arfan Maulana

Website portofolio pribadi siswa **TJKT SMK Wikrama Bogor**.

## Keahlian
- Linux — 84%
- Cloud Computing — 80%
- MikroTik — 80%
- Cybersecurity — 77%
- Cabling — 60%

## Cara Menjalankan Secara Lokal
Buka file `index.html` langsung di browser. Tidak perlu install apa pun
dan tidak perlu internet (HTML, CSS, dan JavaScript sudah dalam satu file).

## Publish ke GitHub Pages
1. Buat repository baru di https://github.com/new
   - Nama: `portofolio-muhammad-arfan-maulana`
   - Visibility: **Public**
   - Jangan centang "Add a README" (repo harus kosong dulu)
2. Push dari folder ini:
   ```powershell
   git init
   git add .
   git commit -m "Portofolio Muhammad Arfan Maulana - TJKT SMK Wikrama Bogor"
   git branch -M main
   git remote add origin https://github.com/panxz12/portofolio-Muhammad-Arfan-Maulana.git
   git push -u origin main
   ```
   Saat push pertama, Git Credential Manager akan membuka browser untuk login GitHub.
3. Aktifkan GitHub Pages:
   - Buka repo di GitHub → **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / folder **/ (root)** → Save
4. Website bisa diakses di:
   `https://panxz12.github.io/portofolio-Muhammad-Arfan-Maulana/`

## Catatan
- Foto profil menyusul — saat ini memakai inisial "AM".
- Ganti link GitHub / LinkedIn / Instagram / email contoh di `index.html`
  (bagian Kontak) dengan akun asli.
