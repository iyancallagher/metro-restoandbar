# Tugas: Halaman Admin (Login, Ubah Status, Upload Foto)

## Konteks Project
Website menu sederhana. Pengunjung melihat daftar menu, admin mengubah status dan foto menu.

- Vue 3 + Vite, **JavaScript** (bukan TypeScript), `<script setup>`
- Vue Router
- Supabase (database, auth, storage) lewat `@supabase/supabase-js`
- ESLint, Oxlint, Prettier

## Yang Sudah Ada (jangan dibuat ulang)
- `src/lib/supabase.js` mengekspor `supabase`
- `.env.local` berisi `VITE_SUPABASE_URL` dan `VITE_SUPABASE_PUBLISHABLE_KEY`
- `src/App.vue` hanya berisi `<RouterView />`
- `src/router/index.js` dengan route `/`
- `src/views/MenuView.vue` (halaman publik, sudah berjalan)

## Database (sudah dibuat, jangan diubah)

**kategori**: `id` bigint PK, `nama` text unik, `urutan` int

**menu**: `id` bigint PK, `kategori_id` FK ke kategori, `nama` text, `deskripsi` text (boleh null), `harga` int, `foto_url` text (boleh null), `tersedia` boolean

**Hak akses (RLS aktif)**
- Publik: hanya baca `kategori` dan `menu`
- User login: hanya boleh update kolom `tersedia` dan `foto_url` pada `menu`
- Tidak ada hak tambah atau hapus data

**Storage**: bucket publik `menu-images`, maksimal 2 MB, tipe `image/jpeg`, `image/png`, `image/webp`. User login hanya boleh upload (tidak boleh timpa atau hapus).

**Auth**: akun admin sudah dibuat manual di dashboard. Pendaftaran umum dimatikan.

## Yang Harus Dibuat

### 1. Login (`/login`, `src/views/LoginView.vue`)
- Form email dan password, pakai `supabase.auth.signInWithPassword`
- Tombol nonaktif saat proses berjalan
- Tampilkan pesan error di halaman, bukan `alert`
- Berhasil login diarahkan ke `/admin`
- Tidak ada fitur daftar akun

### 2. Proteksi route
- Navigation guard memakai `supabase.auth.getSession()`
- Belum login membuka `/admin` diarahkan ke `/login`
- Sudah login membuka `/login` diarahkan ke `/admin`

### 3. Dashboard (`/admin`, `src/views/AdminView.vue`)
- Daftar menu dikelompokkan per kategori (urut `urutan`, lalu `id` menu)
- Tiap menu: foto atau placeholder, nama, harga (format Rupiah), status
- Tombol logout (`supabase.auth.signOut`) lalu kembali ke `/login`
- State loading, error, dan data kosong

### 4. Ubah status
- Toggle **Tersedia / Kosong** per menu (kolom `tersedia`)
- Nonaktifkan toggle selama menyimpan
- Tampilan berubah hanya jika update berhasil
- Pakai `.select()` setelah `update` dan anggap gagal jika tidak ada baris yang kembali

### 5. Upload foto
- Input file per menu, `accept="image/jpeg,image/png,image/webp"`
- Validasi tipe dan ukuran (maksimal 2 MB) sebelum upload
- Nama file unik: `{menuId}-{Date.now()}.{ext}`, tanpa `upsert`
- Upload ke `menu-images`, ambil URL dengan `getPublicUrl`, simpan ke `menu.foto_url`
- Tampilkan proses upload dan perbarui foto tanpa refresh

## Tampilan
- Mobile first, karena admin kemungkinan memakai HP
- CSS `scoped` biasa, tanpa library UI tambahan
- Teks antarmuka berbahasa Indonesia

## Batasan
- Jangan pakai `service_role` atau secret key
- Jangan tampilkan atau commit isi `.env.local`
- Jangan pakai `@supabase/ssr` atau pola Next.js
- Di luar cakupan: tambah, edit, hapus menu, dan hapus foto lama

## Kriteria Selesai
- [ ] `/admin` tidak bisa dibuka tanpa login
- [ ] Login salah menampilkan pesan error
- [ ] Perubahan status terlihat di halaman publik setelah refresh
- [ ] Foto terupload tampil di halaman admin dan publik
- [ ] File di atas 2 MB atau bukan gambar ditolak dengan pesan jelas
- [ ] Setelah logout, `/admin` terkunci lagi
- [ ] `npm run build` berhasil