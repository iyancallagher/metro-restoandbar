<script setup>
import { ref } from 'vue'
import { supabase } from '@/lib/supabase'

const props = defineProps({
  kategori: { type: Array, required: true },
})
const emit = defineEmits(['close', 'changed'])

const editId = ref(null) // null = tambah baru
const nama = ref('')
const urutan = ref(urutanBerikutnya())
const saving = ref(false)
const errorMsg = ref('')

function urutanBerikutnya() {
  return Math.max(0, ...props.kategori.map((k) => k.urutan)) + 1
}

function reset() {
  editId.value = null
  nama.value = ''
  urutan.value = urutanBerikutnya()
  errorMsg.value = ''
}

function edit(kat) {
  editId.value = kat.id
  nama.value = kat.nama
  urutan.value = kat.urutan
  errorMsg.value = ''
}

async function simpan() {
  const namaBersih = nama.value.trim()
  if (!namaBersih) {
    errorMsg.value = 'Nama kategori wajib diisi.'
    return
  }

  saving.value = true
  errorMsg.value = ''
  const payload = { nama: namaBersih, urutan: urutan.value || 0 }

  const query = editId.value
    ? supabase.from('kategori').update(payload).eq('id', editId.value)
    : supabase.from('kategori').insert(payload)

  const { data, error } = await query.select()
  saving.value = false

  if (error || !data?.length) {
    errorMsg.value =
      error?.code === '23505'
        ? 'Nama kategori sudah dipakai.'
        : (error?.message ?? 'Gagal menyimpan kategori.')
    return
  }

  reset()
  emit('changed')
}

async function hapus(kat) {
  errorMsg.value = ''
  if (kat.menu?.length) {
    errorMsg.value = `"${kat.nama}" masih berisi ${kat.menu.length} menu. Pindahkan atau hapus menunya dulu.`
    return
  }
  if (!window.confirm(`Hapus kategori "${kat.nama}"?`)) return

  saving.value = true
  const { data, error } = await supabase.from('kategori').delete().eq('id', kat.id).select()
  saving.value = false

  if (error || !data?.length) {
    errorMsg.value = error?.message ?? 'Gagal menghapus kategori.'
    return
  }

  if (editId.value === kat.id) reset()
  emit('changed')
}
</script>

<template>
  <div class="overlay">
    <div class="modal">
      <h2>Kelola Kategori</h2>

      <ul>
        <li v-for="k in kategori" :key="k.id">
          <span>{{ k.urutan }}. {{ k.nama }} ({{ k.menu?.length ?? 0 }})</span>
          <button type="button" :disabled="saving" @click="edit(k)">Edit</button>
          <button type="button" class="danger" :disabled="saving" @click="hapus(k)">Hapus</button>
        </li>
      </ul>

      <form @submit.prevent="simpan">
        <label>
          {{ editId ? 'Ubah nama kategori' : 'Kategori baru' }}
          <input v-model="nama" type="text" required />
        </label>
        <label>
          Urutan tampil
          <input v-model.number="urutan" type="number" step="1" required />
        </label>

        <p v-if="errorMsg" class="error">{{ errorMsg }}</p>

        <div class="actions">
          <button v-if="editId" type="button" :disabled="saving" @click="reset">Batal edit</button>
          <button type="submit" class="primary" :disabled="saving">
            {{ saving ? 'Memproses…' : editId ? 'Simpan' : 'Tambah' }}
          </button>
        </div>
      </form>

      <button type="button" :disabled="saving" @click="emit('close')">Tutup</button>
    </div>
  </div>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  z-index: 200;
  display: grid;
  place-items: center;
  padding: 16px;
  background: rgba(0, 0, 0, 0.7);
}
.modal {
  box-sizing: border-box;
  width: 100%;
  max-width: 420px;
  max-height: 90dvh;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 20px;
  background: #0f131e;
  border: 1px solid rgba(204, 161, 104, 0.4);
  border-radius: 14px;
  color: #efc695;
}
h2 {
  margin: 0;
  font-size: 18px;
}
ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
li {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 0;
  border-bottom: 1px solid rgba(104, 87, 70, 0.4);
  font-size: 13px;
}
li span {
  flex: 1;
}
form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
label {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 12px;
  color: #a78a68;
}
input {
  box-sizing: border-box;
  width: 100%;
  padding: 10px;
  background: #090e18;
  border: 1px solid #685746;
  border-radius: 8px;
  color: #efc695;
  font: inherit;
  font-size: 16px;
}
.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
button {
  padding: 7px 12px;
  background: transparent;
  border: 1px solid #685746;
  border-radius: 8px;
  color: #a78a68;
  font: inherit;
  font-size: 12px;
  cursor: pointer;
}
button.primary {
  background: #cca168;
  border-color: #cca168;
  color: #090e18;
  font-weight: 700;
}
button.danger {
  color: #f4a0a0;
  border-color: rgba(220, 80, 80, 0.4);
}
button:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}
.error {
  margin: 0;
  font-size: 12px;
  color: #f4a0a0;
}
</style>