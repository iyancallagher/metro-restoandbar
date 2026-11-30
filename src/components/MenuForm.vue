<script setup>
import { ref } from 'vue'
import { supabase } from '@/lib/supabase'

const props = defineProps({
  menu: { type: Object, default: null }, // null = tambah baru
  kategori: { type: Array, required: true },
})
const emit = defineEmits(['close', 'saved'])

// kategori_id tidak ikut di data menu, jadi dicari dari daftar kategori
const kategoriAwal = props.kategori.find((k) => k.menu?.some((m) => m.id === props.menu?.id))

const form = ref({
  kategori_id: kategoriAwal?.id ?? props.kategori[0]?.id,
  nama: props.menu?.nama ?? '',
  deskripsi: props.menu?.deskripsi ?? '',
  harga: props.menu?.harga ?? '',
})
const saving = ref(false)
const errorMsg = ref('')

async function simpan() {
  const nama = form.value.nama.trim()
  if (!nama) {
    errorMsg.value = 'Nama menu wajib diisi.'
    return
  }

  saving.value = true
  errorMsg.value = ''

  const payload = {
    kategori_id: form.value.kategori_id,
    nama,
    deskripsi: form.value.deskripsi.trim() || null,
    harga: form.value.harga,
  }

  const query = props.menu
    ? supabase.from('menu').update(payload).eq('id', props.menu.id)
    : supabase.from('menu').insert(payload)

  const { data, error } = await query.select()
  saving.value = false

  if (error || !data?.length) {
    errorMsg.value = error?.message ?? 'Gagal menyimpan menu.'
    return
  }
  emit('saved')
}
</script>

<template>
  <div class="overlay">
    <form class="modal" @submit.prevent="simpan">
      <h2>{{ menu ? 'Edit Menu' : 'Tambah Menu' }}</h2>

      <label>
        Kategori
        <select v-model="form.kategori_id" required>
          <option v-for="k in kategori" :key="k.id" :value="k.id">{{ k.nama }}</option>
        </select>
      </label>

      <label>
        Nama
        <input v-model="form.nama" type="text" required />
      </label>

      <label>
        Deskripsi (opsional)
        <textarea v-model="form.deskripsi" rows="3"></textarea>
      </label>

      <label>
        Harga (Rupiah)
        <input v-model.number="form.harga" type="number" min="0" step="1" required />
      </label>

      <p v-if="errorMsg" class="error">{{ errorMsg }}</p>

      <div class="actions">
        <button type="button" :disabled="saving" @click="emit('close')">Batal</button>
        <button type="submit" class="primary" :disabled="saving">
          {{ saving ? 'Menyimpan…' : 'Simpan' }}
        </button>
      </div>
    </form>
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
  max-width: 400px;
  max-height: 90dvh;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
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
label {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 12px;
  color: #a78a68;
}
input,
select,
textarea {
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
  padding: 9px 18px;
  background: transparent;
  border: 1px solid #685746;
  border-radius: 8px;
  color: #a78a68;
  font: inherit;
  cursor: pointer;
}
button.primary {
  background: #cca168;
  border-color: #cca168;
  color: #090e18;
  font-weight: 700;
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