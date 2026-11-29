<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { supabase } from '@/lib/supabase'
import { Crown, Mail, Lock, AlertTriangle, LogIn } from '@lucide/vue'

const router = useRouter()
const email = ref('')
const password = ref('')
const loading = ref(false)
const errorMsg = ref('')

async function handleLogin() {
  loading.value = true
  errorMsg.value = ''

  const { error } = await supabase.auth.signInWithPassword({
    email: email.value,
    password: password.value,
  })

  loading.value = false
  if (error) {
    errorMsg.value =
      error.message === 'Invalid login credentials'
        ? 'Email atau kata sandi salah.'
        : error.message
  } else {
    router.push('/admin')
  }
}
</script>

<template>
  <div class="page">
    <!-- Corner ornaments (pure CSS) -->
    <span class="corner tl" aria-hidden="true"></span>
    <span class="corner tr" aria-hidden="true"></span>
    <span class="corner bl" aria-hidden="true"></span>
    <span class="corner br" aria-hidden="true"></span>

    <div class="card">
      <!-- Header -->
      <div class="card-header">
        <Crown class="crown-icon" :size="40" :stroke-width="1.5" />
        <h1 class="title">Metro <span class="title-accent">Resto</span></h1>
        <p class="subtitle">— &amp; Bar · Panel Admin —</p>
        <div class="divider"></div>
      </div>

      <!-- Form -->
      <form class="form" @submit.prevent="handleLogin" novalidate>
        <div class="field">
          <label class="label" for="email">Email</label>
          <div class="input-wrap">
            <Mail class="input-icon" :size="16" :stroke-width="1.5" />
            <input
              id="email"
              v-model="email"
              type="email"
              class="input"
              placeholder="admin@email.com"
              required
              autocomplete="username"
            />
          </div>
        </div>

        <div class="field">
          <label class="label" for="password">Kata Sandi</label>
          <div class="input-wrap">
            <Lock class="input-icon" :size="16" :stroke-width="1.5" />
            <input
              id="password"
              v-model="password"
              type="password"
              class="input"
              placeholder="••••••••"
              required
              autocomplete="current-password"
            />
          </div>
        </div>

        <p v-if="errorMsg" class="error-msg" role="alert">
          <AlertTriangle class="error-icon" :size="16" :stroke-width="1.5" />
          {{ errorMsg }}
        </p>

        <button class="btn" type="submit" :disabled="loading">
          <span v-if="loading" class="spinner" aria-label="Memuat"></span>
          <template v-else>
            <LogIn :size="16" :stroke-width="1.5" />
            <span>Masuk</span>
          </template>
        </button>
      </form>

      <div class="divider"></div>
      <p class="footer-note">Hanya untuk admin yang berwenang</p>
    </div>
  </div>
</template>

<style scoped>
/* ── Palette ──────────────────────────────────────────── */
/* Deep Navy      #0F131E  |  Midnight Navy   #090E18     */
/* Champagne Gold #EFC695  |  Antique Gold    #CCA168     */
/* Soft Gold      #DDB481  |  Warm Dark Bronze #3D2F23    */
/* Charcoal Taupe #685746  |  Muted Antique Gold #A78A68  */
/* ────────────────────────────────────────────────────── */

.page {
  min-height: 100dvh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #0F131E;
  background-image:
    radial-gradient(ellipse 60% 40% at 50% 0%, #1a2235 0%, transparent 70%),
    repeating-linear-gradient(
      45deg, transparent, transparent 60px,
      rgba(204, 161, 104, 0.03) 60px,
      rgba(204, 161, 104, 0.03) 61px
    );
  padding: 24px 16px;
  position: relative;
  overflow: hidden;
  font-family: 'Georgia', 'Times New Roman', serif;
}

/* Corner ornaments via CSS border trick */
.corner {
  position: fixed;
  width: 36px;
  height: 36px;
  pointer-events: none;
  opacity: 0.25;
}
.corner::before,
.corner::after {
  content: '';
  position: absolute;
  background: #CCA168;
}
.corner::before { width: 100%; height: 1px; top: 0; left: 0; }
.corner::after  { width: 1px; height: 100%; top: 0; left: 0; }
.corner.tl { top: 20px; left: 20px; }
.corner.tr { top: 20px; right: 20px; transform: scaleX(-1); }
.corner.bl { bottom: 20px; left: 20px; transform: scaleY(-1); }
.corner.br { bottom: 20px; right: 20px; transform: scale(-1); }

/* Card */
.card {
  width: 100%;
  max-width: 380px;
  background: linear-gradient(160deg, #141927 0%, #0F131E 60%, #0a0e17 100%);
  border: 1px solid rgba(204, 161, 104, 0.35);
  border-radius: 20px;
  padding: 36px 28px 28px;
  box-shadow:
    0 0 0 1px rgba(239, 198, 149, 0.08),
    0 8px 40px rgba(0, 0, 0, 0.6),
    inset 0 1px 0 rgba(239, 198, 149, 0.15);
  position: relative;
}

/* Header */
.card-header { text-align: center; margin-bottom: 28px; }

.crown-icon {
  color: #EFC695;
  filter: drop-shadow(0 0 8px rgba(239, 198, 149, 0.5));
  margin: 0 auto 10px;
  display: block;
}

.title {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: #EFC695;
  margin: 0 0 4px;
  text-shadow: 0 2px 10px rgba(239, 198, 149, 0.3);
}
.title-accent { color: #CCA168; }

.subtitle {
  font-size: 11px;
  letter-spacing: 5px;
  text-transform: uppercase;
  color: #A78A68;
  margin: 0 0 20px;
}

.divider {
  height: 1px;
  background: linear-gradient(90deg, transparent, #CCA168 30%, #EFC695 50%, #CCA168 70%, transparent);
  margin: 0 auto;
  max-width: 260px;
}

/* Form */
.form { display: flex; flex-direction: column; gap: 18px; margin: 24px 0 20px; }

.field { display: flex; flex-direction: column; gap: 7px; }

.label {
  font-size: 11px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #CCA168;
  font-weight: 600;
}

.input-wrap {
  position: relative;
  display: flex;
  align-items: center;
}

.input-icon {
  position: absolute;
  left: 13px;
  color: #685746;
  pointer-events: none;
  flex-shrink: 0;
}

.input {
  width: 100%;
  padding: 12px 14px 12px 40px;
  background: rgba(9, 14, 24, 0.8);
  border: 1px solid rgba(104, 87, 70, 0.6);
  border-radius: 10px;
  color: #EFC695;
  font-size: 15px;
  font-family: inherit;
  transition: border-color 0.2s, box-shadow 0.2s;
  box-sizing: border-box;
}
.input::placeholder { color: rgba(167, 138, 104, 0.4); }
.input:focus {
  outline: none;
  border-color: #CCA168;
  box-shadow: 0 0 0 3px rgba(204, 161, 104, 0.15), inset 0 1px 3px rgba(0,0,0,0.3);
}

/* Error */
.error-msg {
  background: rgba(180, 60, 60, 0.15);
  border: 1px solid rgba(220, 80, 80, 0.3);
  border-radius: 8px;
  padding: 10px 14px;
  color: #f4a0a0;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
}
.error-icon { flex-shrink: 0; }

/* Button */
.btn {
  width: 100%;
  padding: 14px;
  background: linear-gradient(135deg, #EFC695 0%, #CCA168 50%, #DDB481 100%);
  color: #0F131E;
  border: none;
  border-radius: 10px;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  cursor: pointer;
  font-family: inherit;
  transition: opacity 0.2s, transform 0.15s, box-shadow 0.2s;
  box-shadow: 0 4px 20px rgba(204, 161, 104, 0.35);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 50px;
}
.btn:hover:not(:disabled) {
  opacity: 0.9;
  transform: translateY(-1px);
  box-shadow: 0 6px 24px rgba(204, 161, 104, 0.5);
}
.btn:active:not(:disabled) { transform: translateY(0); }
.btn:disabled { opacity: 0.55; cursor: not-allowed; }

/* Spinner */
.spinner {
  width: 18px;
  height: 18px;
  border: 2px solid rgba(15, 19, 30, 0.3);
  border-top-color: #0F131E;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
  display: inline-block;
}
@keyframes spin { to { transform: rotate(360deg); } }

.footer-note {
  text-align: center;
  font-size: 11px;
  color: rgba(104, 87, 70, 0.7);
  letter-spacing: 1px;
  margin: 14px 0 0;
}
</style>
