<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { supabase } from '@/lib/supabase'
import {
  Crown,
  LogOut,
  Camera,
  Check,
  X,
  AlertTriangle,
  FolderOpen,
  Upload,
  RefreshCw,
  ToggleLeft,
  ToggleRight,
} from '@lucide/vue'
import MenuForm from '@/components/MenuForm.vue'
import KategoriForm from '@/components/KategoriForm.vue'

const router = useRouter()
const kategori = ref([])
const loading = ref(true)
const errorMsg = ref('')

const toggleLoading = ref({})
const uploadLoading = ref({})
const uploadError = ref({})

const formBuka = ref(false)
const menuDiedit = ref(null)
const kategoriBuka = ref(false)

const rupiah = (n) => 'Rp\u00A0' + Number(n).toLocaleString('id-ID')

async function fetchData() {
  loading.value = !kategori.value.length
  errorMsg.value = ''
  const { data, error } = await supabase
    .from('kategori')
    .select('id, nama, urutan, menu(id, nama, deskripsi, harga, foto_url, tersedia)')
    .order('urutan')
    .order('id', { referencedTable: 'menu' })

  if (error) errorMsg.value = error.message
  else kategori.value = data ?? []
  loading.value = false
}

async function handleLogout() {
  await supabase.auth.signOut()
  router.push('/login')
}

function bukaForm(menu = null) {
  menuDiedit.value = menu
  formBuka.value = true
}

async function selesaiSimpan() {
  formBuka.value = false
  await fetchData()
}

async function hapusMenu(menu) {
  if (!window.confirm(`Hapus menu "${menu.nama}"?`)) return

  const { data, error } = await supabase.from('menu').delete().eq('id', menu.id).select()
  if (error || !data?.length) {
    window.alert(error?.message ?? 'Gagal menghapus menu.')
    return
  }
  await fetchData()
}

async function toggleStatus(menu) {
  if (toggleLoading.value[menu.id]) return
  toggleLoading.value[menu.id] = true

  const newVal = !menu.tersedia
  const { data, error } = await supabase
    .from('menu')
    .update({ tersedia: newVal })
    .eq('id', menu.id)
    .select()

  if (!error && data?.length) {
    menu.tersedia = newVal
  }
  toggleLoading.value[menu.id] = false
}

async function handleUpload(menu, event) {
  const file = event.target.files[0]
  if (!file) return

  uploadError.value[menu.id] = ''

  const allowed = ['image/jpeg', 'image/png', 'image/webp']
  if (!allowed.includes(file.type)) {
    uploadError.value[menu.id] = 'Hanya JPEG, PNG, atau WebP yang diizinkan.'
    event.target.value = ''
    return
  }
  if (file.size > 2 * 1024 * 1024) {
    uploadError.value[menu.id] = 'Ukuran file melebihi 2 MB.'
    event.target.value = ''
    return
  }

  uploadLoading.value[menu.id] = true
  const ext = file.name.split('.').pop()
  const fileName = `${menu.id}-${Date.now()}.${ext}`

  const { error: uploadErr } = await supabase.storage
    .from('menu-images')
    .upload(fileName, file, { upsert: false })

  if (uploadErr) {
    uploadError.value[menu.id] = uploadErr.message
    uploadLoading.value[menu.id] = false
    event.target.value = ''
    return
  }

  const { data: urlData } = supabase.storage.from('menu-images').getPublicUrl(fileName)
  const fotoUrl = urlData.publicUrl

  const { data: updated, error: updateErr } = await supabase
    .from('menu')
    .update({ foto_url: fotoUrl })
    .eq('id', menu.id)
    .select()

  if (!updateErr && updated?.length) {
    menu.foto_url = fotoUrl
  } else {
    uploadError.value[menu.id] = updateErr?.message ?? 'Gagal menyimpan URL foto.'
  }

  uploadLoading.value[menu.id] = false
  event.target.value = ''
}

onMounted(fetchData)
</script>

<template>
  <div class="page">
    <!-- Navbar -->
    <header class="navbar">
      <div class="navbar-inner">
        <div class="brand">
          <Crown class="brand-crown" :size="22" :stroke-width="1.5" />
          <span class="brand-text">Metro <span class="brand-accent">Resto &amp; Bar</span></span>
          <span class="brand-sub">Admin</span>
        </div>
        <button class="logout-btn" @click="handleLogout">
          <LogOut :size="15" :stroke-width="1.5" />
          <span>Keluar</span>
        </button>
      </div>
    </header>

    <main class="main">
      <KategoriForm v-if="kategoriBuka" :kategori="kategori" @close="kategoriBuka = false" @changed="fetchData" />
      <!-- Loading -->
      <button v-if="!loading" class="retry-btn tambah-btn" @click="kategoriBuka = true">
        Kelola Kategori
      </button>
      <div v-if="loading" class="state-box">
        <div class="loader"></div>
        <p>Memuat data menu…</p>
      </div>

      <!-- Error -->
      <div v-else-if="errorMsg" class="state-box error-state">
        <AlertTriangle :size="40" :stroke-width="1.2" />
        <p>{{ errorMsg }}</p>
        <button class="retry-btn" @click="fetchData">
          <RefreshCw :size="14" :stroke-width="1.5" />
          Coba Lagi
        </button>
      </div>

      <!-- Empty -->
      <div v-else-if="!kategori.length" class="state-box">
        <FolderOpen :size="44" :stroke-width="1.2" />
        <p>Belum ada data menu.</p>
      </div>

      <!-- Data -->
      <template v-else>
        <div class="page-title">
          <div class="divider-line"></div>
          <h1 class="heading">Kelola Menu</h1>
          <div class="divider-line"></div>
        </div>

        <button class="retry-btn tambah-btn" @click="bukaForm()">+ Tambah Menu</button>

        <section v-for="kat in kategori" :key="kat.id" class="section">
          <h2 class="section-title">{{ kat.nama }}</h2>

          <div v-if="!kat.menu?.length" class="empty-cat">Belum ada menu di kategori ini.</div>

          <div v-else class="grid">
            <article v-for="menu in kat.menu" :key="menu.id" class="card" :class="{ kosong: !menu.tersedia }">
              <!-- Foto -->
              <div class="foto-wrap">
                <img v-if="menu.foto_url" :src="menu.foto_url" :alt="menu.nama" class="foto" />
                <div v-else class="foto-placeholder">
                  <Camera :size="28" :stroke-width="1.2" />
                  <span>Belum ada foto</span>
                </div>

                <!-- Badge status -->
                <span class="badge" :class="menu.tersedia ? 'badge-tersedia' : 'badge-kosong'">
                  <Check v-if="menu.tersedia" :size="10" :stroke-width="2.5" />
                  <X v-else :size="10" :stroke-width="2.5" />
                  {{ menu.tersedia ? 'Tersedia' : 'Kosong' }}
                </span>
              </div>

              <!-- Info -->
              <div class="card-body">
                <h3 class="menu-nama">{{ menu.nama }}</h3>
                <p v-if="menu.deskripsi" class="menu-deskripsi">{{ menu.deskripsi }}</p>
                <p class="menu-harga">{{ rupiah(menu.harga) }}</p>

                <!-- Toggle status -->
                <button class="toggle-btn" :class="menu.tersedia ? 'toggle-tersedia' : 'toggle-kosong'"
                  :disabled="toggleLoading[menu.id]" @click="toggleStatus(menu)">
                  <span v-if="toggleLoading[menu.id]" class="spinner-sm"></span>
                  <template v-else>
                    <ToggleRight v-if="menu.tersedia" :size="15" :stroke-width="1.8" />
                    <ToggleLeft v-else :size="15" :stroke-width="1.8" />
                    <span>{{ menu.tersedia ? 'Tandai Kosong' : 'Tandai Tersedia' }}</span>
                  </template>
                </button>

                <!-- Upload foto -->
                <label class="upload-label" :class="{ 'upload-busy': uploadLoading[menu.id] }">
                  <span v-if="uploadLoading[menu.id]" class="spinner-sm"></span>
                  <template v-else>
                    <Upload :size="13" :stroke-width="1.8" />
                    <span>Ganti Foto</span>
                  </template>
                  <input type="file" accept="image/jpeg,image/png,image/webp" class="hidden-input"
                    :disabled="uploadLoading[menu.id]" @change="handleUpload(menu, $event)" />
                </label>

                <!-- Edit & hapus -->
                <div class="aksi">
                  <button class="toggle-btn toggle-tersedia" @click="bukaForm(menu)">Edit</button>
                  <button class="toggle-btn hapus-btn" @click="hapusMenu(menu)">Hapus</button>
                </div>

                <p v-if="uploadError[menu.id]" class="upload-error">
                  <AlertTriangle :size="12" :stroke-width="1.8" />
                  {{ uploadError[menu.id] }}
                </p>
              </div>
            </article>
          </div>
        </section>
      </template>
    </main>

    <MenuForm v-if="formBuka" :menu="menuDiedit" :kategori="kategori" @close="formBuka = false"
      @saved="selesaiSimpan" />
  </div>
</template>

<style scoped>
/* ── Palette ──────────────────────────────────────────── */
/* Deep Navy      #0F131E  |  Midnight Navy   #090E18     */
/* Champagne Gold #EFC695  |  Antique Gold    #CCA168     */
/* Soft Gold      #DDB481  |  Warm Dark Bronze #3D2F23    */
/* Charcoal Taupe #685746  |  Muted Antique Gold #A78A68  */
/* ────────────────────────────────────────────────────── */

*,
*::before,
*::after {
  box-sizing: border-box;
}

.page {
  min-height: 100dvh;
  background-color: #0F131E;
  background-image:
    repeating-linear-gradient(45deg, transparent, transparent 60px,
      rgba(204, 161, 104, 0.025) 60px,
      rgba(204, 161, 104, 0.025) 61px);
  font-family: 'Georgia', 'Times New Roman', serif;
  color: #EFC695;
}

/* ── Navbar ─────────────────────────────────────────── */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: linear-gradient(180deg, #090E18 0%, rgba(9, 14, 24, 0.95) 100%);
  border-bottom: 1px solid rgba(204, 161, 104, 0.3);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
}

.navbar-inner {
  max-width: 900px;
  margin: 0 auto;
  padding: 14px 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: flex;
  align-items: center;
  gap: 8px;
}

.brand-crown {
  color: #EFC695;
  filter: drop-shadow(0 0 6px rgba(239, 198, 149, 0.4));
  flex-shrink: 0;
}

.brand-text {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #EFC695;
}

.brand-accent {
  color: #CCA168;
}

.brand-sub {
  font-size: 10px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #685746;
  align-self: flex-end;
  margin-bottom: 2px;
}

.logout-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  background: transparent;
  border: 1px solid rgba(104, 87, 70, 0.6);
  border-radius: 8px;
  color: #A78A68;
  font-size: 13px;
  font-family: inherit;
  cursor: pointer;
  letter-spacing: 1px;
  transition: border-color 0.2s, color 0.2s, background 0.2s;
}

.logout-btn:hover {
  border-color: #CCA168;
  color: #EFC695;
  background: rgba(204, 161, 104, 0.08);
}

/* ── Main ───────────────────────────────────────────── */
.main {
  max-width: 900px;
  margin: 0 auto;
  padding: 24px 16px 48px;
}

/* Page title */
.page-title {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 28px;
}

.divider-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, #685746);
}

.page-title .divider-line:last-child {
  background: linear-gradient(90deg, #685746, transparent);
}

.heading {
  font-size: 13px;
  letter-spacing: 5px;
  text-transform: uppercase;
  color: #CCA168;
  white-space: nowrap;
  margin: 0;
  font-weight: normal;
}

/* ── State boxes ─────────────────────────────────────── */
.state-box {
  min-height: 60vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
  color: #685746;
  font-size: 15px;
  letter-spacing: 1px;
}

.error-state {
  color: #f4a0a0;
}

.loader {
  width: 36px;
  height: 36px;
  border: 3px solid rgba(204, 161, 104, 0.2);
  border-top-color: #CCA168;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.retry-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-top: 8px;
  padding: 8px 20px;
  background: transparent;
  border: 1px solid rgba(220, 80, 80, 0.4);
  border-radius: 8px;
  color: #f4a0a0;
  font-family: inherit;
  cursor: pointer;
  font-size: 13px;
  letter-spacing: 1px;
  transition: background 0.2s;
}

.retry-btn:hover {
  background: rgba(220, 80, 80, 0.1);
}

/* ── Section ─────────────────────────────────────────── */
.section {
  margin-bottom: 36px;
}

.section-title {
  font-size: 11px;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: #A78A68;
  margin: 0 0 16px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(104, 87, 70, 0.4);
  display: flex;
  align-items: center;
  gap: 10px;
}

.section-title::before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 14px;
  background: linear-gradient(180deg, #EFC695, #CCA168);
  border-radius: 2px;
  flex-shrink: 0;
}

.empty-cat {
  color: #3D2F23;
  font-size: 13px;
  padding: 12px 0;
}

/* ── Grid ────────────────────────────────────────────── */
.grid {
  display: grid;
  gap: 14px;
  grid-template-columns: repeat(auto-fill, minmax(165px, 1fr));
}

/* ── Card ────────────────────────────────────────────── */
.card {
  background: linear-gradient(160deg, #141927 0%, #0F131E 100%);
  border: 1px solid rgba(104, 87, 70, 0.4);
  border-radius: 14px;
  overflow: hidden;
  transition: border-color 0.25s, box-shadow 0.25s, opacity 0.25s;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.card:hover {
  border-color: rgba(204, 161, 104, 0.5);
  box-shadow: 0 6px 28px rgba(0, 0, 0, 0.5), 0 0 0 1px rgba(204, 161, 104, 0.1);
}

.card.kosong {
  opacity: 0.55;
  border-color: rgba(104, 87, 70, 0.2);
}

/* Foto */
.foto-wrap {
  position: relative;
  width: 100%;
  aspect-ratio: 1;
  overflow: hidden;
}

.foto {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.3s;
}

.card:hover .foto {
  transform: scale(1.04);
}

.foto-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: linear-gradient(135deg, #090E18 0%, #0F131E 100%);
  color: #3D2F23;
  font-size: 11px;
  letter-spacing: 1px;
  text-align: center;
  padding: 8px;
}

.badge {
  position: absolute;
  bottom: 8px;
  left: 8px;
  padding: 3px 8px;
  border-radius: 20px;
  font-size: 10px;
  letter-spacing: 1px;
  font-weight: 700;
  text-transform: uppercase;
  display: flex;
  align-items: center;
  gap: 4px;
}

.badge-tersedia {
  background: rgba(15, 19, 30, 0.85);
  color: #EFC695;
  border: 1px solid rgba(239, 198, 149, 0.4);
}

.badge-kosong {
  background: rgba(15, 19, 30, 0.85);
  color: #685746;
  border: 1px solid rgba(104, 87, 70, 0.4);
}

/* Card body */
.card-body {
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.menu-nama {
  font-size: 14px;
  font-weight: 700;
  color: #DDB481;
  margin: 0;
  line-height: 1.3;
}

.menu-deskripsi {
  font-size: 11px;
  color: #685746;
  margin: 0;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.menu-harga {
  font-size: 13px;
  color: #EFC695;
  font-weight: 600;
  margin: 2px 0 6px;
  letter-spacing: 0.5px;
}

/* Toggle button */
.toggle-btn {
  width: 100%;
  padding: 8px;
  border: 1px solid;
  border-radius: 8px;
  font-size: 11px;
  letter-spacing: 1px;
  font-family: inherit;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.15s;
  font-weight: 600;
  min-height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.toggle-btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.toggle-btn:not(:disabled):active {
  transform: scale(0.97);
}

.toggle-tersedia {
  background: rgba(204, 161, 104, 0.1);
  border-color: rgba(204, 161, 104, 0.4);
  color: #CCA168;
}

.toggle-tersedia:hover:not(:disabled) {
  background: rgba(204, 161, 104, 0.18);
  border-color: #CCA168;
}

.toggle-kosong {
  background: rgba(104, 87, 70, 0.1);
  border-color: rgba(104, 87, 70, 0.4);
  color: #A78A68;
}

.toggle-kosong:hover:not(:disabled) {
  background: rgba(104, 87, 70, 0.18);
  border-color: #685746;
}

/* Upload */
.upload-label {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  width: 100%;
  padding: 8px;
  background: rgba(239, 198, 149, 0.07);
  border: 1px dashed rgba(204, 161, 104, 0.35);
  border-radius: 8px;
  color: #A78A68;
  font-size: 11px;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background 0.2s, border-color 0.2s, color 0.2s;
  font-family: inherit;
  min-height: 36px;
}

.upload-label:hover:not(.upload-busy) {
  background: rgba(239, 198, 149, 0.12);
  border-color: rgba(204, 161, 104, 0.6);
  color: #EFC695;
}

.upload-busy {
  opacity: 0.6;
  cursor: not-allowed;
}

.hidden-input {
  display: none;
}

.upload-error {
  font-size: 11px;
  color: #f4a0a0;
  margin: 0;
  display: flex;
  align-items: flex-start;
  gap: 5px;
  line-height: 1.4;
}

/* Spinner small */
.spinner-sm {
  width: 14px;
  height: 14px;
  border: 2px solid rgba(204, 161, 104, 0.2);
  border-top-color: #CCA168;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
  display: inline-block;
  flex-shrink: 0;
}

.tambah-btn {
  margin: 0 0 20px;
  color: #EFC695;
  border-color: #CCA168;
}

.aksi {
  display: flex;
  gap: 6px;
}

.hapus-btn {
  color: #f4a0a0;
  border-color: rgba(220, 80, 80, 0.4);
  background: transparent;
}
</style>
