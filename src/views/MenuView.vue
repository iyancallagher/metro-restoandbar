<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { supabase } from '@/lib/supabase'
import {
  UtensilsCrossed,
  MapPin,
  Clock,
  Star,
  ImageOff,
  ChevronDown,
} from '@lucide/vue'

const kategori  = ref([])
const loading   = ref(true)
const errorMsg  = ref('')
const activeKat = ref(null)
const isScrolled = ref(false)
const pressedId  = ref(null)   // untuk ripple / press effect

// flatten semua menu untuk hero carousel
const featured = computed(() =>
  kategori.value
    .flatMap(k => k.menu ?? [])
    .filter(m => m.tersedia && m.foto_url)
    .slice(0, 5)
)

const heroIdx = ref(0)
let heroTimer = null

function nextHero() {
  if (featured.value.length < 2) return
  heroIdx.value = (heroIdx.value + 1) % featured.value.length
}

const rupiah = (n) =>
  new Intl.NumberFormat('id-ID', {
    style: 'currency', currency: 'IDR', maximumFractionDigits: 0,
  }).format(n)

function scrollToKat(id) {
  activeKat.value = id
  const el  = document.getElementById(`kat-${id}`)
  const bar = document.querySelector('.cat-bar')
  if (!el) return
  const offset = (bar?.offsetHeight ?? 48) + 54 + 8
  const y = el.getBoundingClientRect().top + window.scrollY - offset
  window.scrollTo({ top: y, behavior: 'smooth' })
  // scroll pill into view
  setTimeout(() => {
    document.getElementById(`pill-${id}`)
      ?.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' })
  }, 100)
}

function onScroll() {
  isScrolled.value = window.scrollY > 20
  for (let i = kategori.value.length - 1; i >= 0; i--) {
    const id = kategori.value[i].id
    const el = document.getElementById(`kat-${id}`)
    if (!el) continue
    if (el.getBoundingClientRect().top <= 130) {
      if (activeKat.value !== id) {
        activeKat.value = id
        document.getElementById(`pill-${id}`)
          ?.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' })
      }
      break
    }
  }
}

function pressStart(id) { pressedId.value = id }
function pressEnd()     { setTimeout(() => { pressedId.value = null }, 180) }

onMounted(async () => {
  window.addEventListener('scroll', onScroll, { passive: true })

  const { data, error } = await supabase
    .from('kategori')
    .select('id, nama, urutan, menu(id, nama, deskripsi, harga, foto_url, tersedia)')
    .order('urutan')
    .order('id', { referencedTable: 'menu' })

  if (error) { errorMsg.value = error.message }
  else {
    kategori.value = data ?? []
    if (data?.length) activeKat.value = data[0].id
  }
  loading.value = false

  heroTimer = setInterval(nextHero, 3800)
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  clearInterval(heroTimer)
})
</script>

<template>
  <div class="page">

    <!-- ══════════ TOP BAR ══════════ -->
    <header class="topbar" :class="{ solid: isScrolled }">
      <div class="topbar-inner">
        <div class="brand">
          <UtensilsCrossed :size="17" :stroke-width="1.5" class="brand-ico" />
          <span class="brand-name">Metro <b>Resto</b> &amp; Bar</span>
        </div>
        <div class="topbar-meta">
          <Clock :size="12" :stroke-width="1.5" />
          <span>10.00 – 23.00</span>
        </div>
      </div>
    </header>

    <!-- ══════════ HERO CAROUSEL ══════════ -->
    <section class="hero">
      <!-- Slide images -->
      <transition-group name="fade-slide" tag="div" class="hero-slides">
        <div
          v-for="(item, i) in featured"
          v-show="i === heroIdx"
          :key="item.id"
          class="hero-slide"
        >
          <img :src="item.foto_url" :alt="item.nama" class="hero-img" />
          <div class="hero-vignette"></div>
        </div>
      </transition-group>

      <!-- Fallback jika tidak ada foto -->
      <div v-if="!featured.length && !loading" class="hero-fallback">
        <div class="hero-fallback-glow"></div>
      </div>

      <!-- Hero overlay content -->
      <div class="hero-overlay">
        <div class="hero-top">
          <span class="hero-eyebrow">
            <Star :size="10" :stroke-width="2" /> Dine · Drink · Delight
          </span>
        </div>

        <div class="hero-bottom">
          <h1 class="hero-title">
            Metro<br>
            <span class="hero-gold">Resto <span class="amp">&amp;</span> Bar</span>
          </h1>
          <div class="hero-chips">
            <span class="chip"><MapPin :size="11" :stroke-width="1.5"/>Jl. Metro Utama No. 1</span>
            <span class="chip"><Star :size="11" :stroke-width="1.5"/>4.9 · 200+ ulasan</span>
          </div>

          <!-- Dot indicators -->
          <div v-if="featured.length > 1" class="hero-dots">
            <button
              v-for="(_, i) in featured"
              :key="i"
              class="dot"
              :class="{ active: i === heroIdx }"
              @click="heroIdx = i"
              :aria-label="`Slide ${i + 1}`"
            ></button>
          </div>

          <button class="hero-scroll-btn" @click="scrollToKat(kategori[0]?.id)">
            Lihat Menu
            <ChevronDown :size="16" :stroke-width="2" class="bounce" />
          </button>
        </div>
      </div>
    </section>

    <!-- ══════════ CATEGORY BAR ══════════ -->
    <nav class="cat-bar">
      <div class="cat-scroll">
        <button
          v-for="k in kategori"
          :key="k.id"
          :id="`pill-${k.id}`"
          class="cat-pill"
          :class="{ active: activeKat === k.id }"
          @click="scrollToKat(k.id)"
        >{{ k.nama }}</button>
      </div>
    </nav>

    <!-- ══════════ LOADING ══════════ -->
    <div v-if="loading" class="state">
      <div class="loader"></div>
      <p>Memuat menu…</p>
    </div>

    <!-- ══════════ ERROR ══════════ -->
    <div v-else-if="errorMsg" class="state err">{{ errorMsg }}</div>

    <!-- ══════════ MENU ══════════ -->
    <main v-else class="main">
      <section
        v-for="k in kategori"
        :key="k.id"
        :id="`kat-${k.id}`"
        class="kat"
      >
        <!-- Heading -->
        <div class="kat-head">
          <span class="kat-name">{{ k.nama }}</span>
          <span class="kat-cnt">{{ k.menu?.length ?? 0 }} item</span>
        </div>

        <p v-if="!k.menu?.length" class="kat-empty">Belum ada menu.</p>

        <!-- GRID 2 kolom -->
        <div v-else class="grid">
          <article
            v-for="m in k.menu"
            :key="m.id"
            class="card"
            :class="{
              habis: !m.tersedia,
              pressed: pressedId === m.id,
            }"
            @touchstart.passive="pressStart(m.id)"
            @touchend.passive="pressEnd"
            @mousedown="pressStart(m.id)"
            @mouseup="pressEnd"
          >
            <!-- Foto besar -->
            <div class="card-foto">
              <img
                v-if="m.foto_url"
                :src="m.foto_url"
                :alt="m.nama"
                class="card-img"
                loading="lazy"
              />
              <div v-else class="card-no-foto">
                <ImageOff :size="30" :stroke-width="1.2" />
              </div>

              <!-- Gradasi bawah supaya teks terbaca -->
              <div class="card-gradient"></div>

              <!-- Harga pill -->
              <span class="card-price">{{ rupiah(m.harga) }}</span>

              <!-- Ribbon habis -->
              <div v-if="!m.tersedia" class="card-ribbon">Habis</div>

              <!-- Status dot -->
              <span
                class="card-dot"
                :class="m.tersedia ? 'dot-on' : 'dot-off'"
              ></span>
            </div>

            <!-- Info -->
            <div class="card-body">
              <h3 class="card-name">{{ m.nama }}</h3>
              <p v-if="m.deskripsi" class="card-desc">{{ m.deskripsi }}</p>
            </div>
          </article>
        </div>
      </section>
    </main>

    <!-- ══════════ FOOTER ══════════ -->
    <footer class="footer">
      <UtensilsCrossed :size="14" :stroke-width="1.2" class="footer-ico" />
      <p class="footer-brand">Metro Resto &amp; Bar</p>
      <p class="footer-sub">© {{ new Date().getFullYear() }}</p>
    </footer>

  </div>
</template>

<style scoped>
/* ── Palette ───────────────────────────────────────────
   #0F131E Deep Navy   #090E18 Midnight Navy
   #EFC695 Champagne   #CCA168 Antique Gold
   #DDB481 Soft Gold   #3D2F23 Warm Bronze
   #685746 Charcoal    #A78A68 Muted Gold
─────────────────────────────────────────────────────── */

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

.page {
  min-height: 100dvh;
  background: #0F131E;
  color: #EFC695;
  font-family: 'Georgia', 'Times New Roman', serif;
  padding-top: 54px; /* kompensasi fixed topbar */
}

/* ════ TOPBAR ════ */
.topbar {
  position: fixed;
  inset: 0 0 auto 0;
  z-index: 300;
  transition: background 0.3s, box-shadow 0.3s, border-color 0.3s;
  border-bottom: 1px solid transparent;
}
.topbar.solid {
  background: rgba(9, 14, 24, 0.97);
  border-color: rgba(104, 87, 70, 0.3);
  box-shadow: 0 4px 24px rgba(0,0,0,0.5);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}
.topbar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 18px;
  max-width: 540px;
  margin: 0 auto;
}
.brand { display: flex; align-items: center; gap: 8px; }
.brand-ico { color: #CCA168; }
.brand-name { font-size: 14px; color: #DDB481; letter-spacing: 0.5px; }
.brand-name b { color: #EFC695; font-weight: 700; }
.topbar-meta {
  display: flex; align-items: center; gap: 5px;
  font-size: 11px; color: #685746;
}

/* ════ HERO ════ */
.hero {
  position: relative;
  height: 100dvh;
  max-height: 680px;
  overflow: hidden;
  background: #090E18;
}

/* Slides */
.hero-slides {
  position: absolute;
  inset: 0;
}
.hero-slide {
  position: absolute;
  inset: 0;
}
.hero-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  /* slow zoom effect */
  animation: heroZoom 8s ease-in-out infinite alternate;
}
@keyframes heroZoom {
  from { transform: scale(1); }
  to   { transform: scale(1.06); }
}

/* Vignette overlay per slide */
.hero-vignette {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(to bottom,
      rgba(9,14,24,0.55) 0%,
      transparent 35%,
      transparent 50%,
      rgba(9,14,24,0.85) 80%,
      rgba(9,14,24,0.98) 100%
    );
}

/* Fallback tanpa foto */
.hero-fallback {
  position: absolute;
  inset: 0;
  background: linear-gradient(160deg, #141927 0%, #090E18 100%);
}
.hero-fallback-glow {
  position: absolute;
  width: 400px; height: 400px;
  top: 50%; left: 50%;
  transform: translate(-50%, -60%);
  background: radial-gradient(ellipse, rgba(204,161,104,0.1) 0%, transparent 70%);
  border-radius: 50%;
}

/* Overlay konten hero */
.hero-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 20px 22px 32px;
  pointer-events: none;
  max-width: 540px;
  margin: 0 auto;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
}

.hero-top { pointer-events: none; }
.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: rgba(239,198,149,0.7);
  padding: 6px 14px;
  border: 1px solid rgba(204,161,104,0.25);
  border-radius: 100px;
  background: rgba(9,14,24,0.4);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}

.hero-bottom {
  display: flex;
  flex-direction: column;
  gap: 16px;
  pointer-events: auto;
}

.hero-title {
  font-size: clamp(40px, 12vw, 60px);
  font-weight: 700;
  letter-spacing: 2px;
  line-height: 1.08;
  color: #fff;
  text-shadow: 0 4px 30px rgba(0,0,0,0.5);
}
.hero-gold {
  background: linear-gradient(135deg, #EFC695, #CCA168);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.amp { font-weight: 300; opacity: 0.6; }

.hero-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 6px 12px;
  background: rgba(9,14,24,0.5);
  border: 1px solid rgba(104,87,70,0.35);
  border-radius: 100px;
  font-size: 11px;
  color: #A78A68;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
}

/* Dot indicators */
.hero-dots {
  display: flex;
  gap: 6px;
  align-items: center;
}
.dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: rgba(239,198,149,0.25);
  border: none;
  cursor: pointer;
  padding: 0;
  transition: width 0.3s, background 0.3s;
  -webkit-tap-highlight-color: transparent;
}
.dot.active {
  width: 20px;
  border-radius: 3px;
  background: #EFC695;
}

/* CTA button */
.hero-scroll-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  align-self: flex-start;
  padding: 14px 28px;
  background: linear-gradient(135deg, #EFC695 0%, #CCA168 100%);
  color: #0F131E;
  border: none;
  border-radius: 100px;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
  font-family: inherit;
  cursor: pointer;
  box-shadow: 0 8px 32px rgba(204,161,104,0.45);
  transition: transform 0.2s, box-shadow 0.2s;
  -webkit-tap-highlight-color: transparent;
}
.hero-scroll-btn:active {
  transform: scale(0.96);
  box-shadow: 0 4px 16px rgba(204,161,104,0.3);
}

/* Bounce animation chevron */
.bounce {
  animation: bounce 1.6s ease-in-out infinite;
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(4px); }
}

/* Fade-slide transition */
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: opacity 0.9s ease, transform 0.9s ease;
  position: absolute;
  inset: 0;
}
.fade-slide-enter-from { opacity: 0; transform: scale(1.04); }
.fade-slide-leave-to   { opacity: 0; }

/* ════ CATEGORY BAR ════ */
.cat-bar {
  position: sticky;
  top: 54px;
  z-index: 200;
  background: rgba(9,14,24,0.97);
  border-bottom: 1px solid rgba(104,87,70,0.2);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
}
.cat-scroll {
  display: flex;
  gap: 0;
  overflow-x: auto;
  scrollbar-width: none;
  padding: 0 14px;
  max-width: 540px;
  margin: 0 auto;
}
.cat-scroll::-webkit-scrollbar { display: none; }
.cat-pill {
  flex-shrink: 0;
  padding: 14px 16px;
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  color: #685746;
  font-size: 12px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  font-family: inherit;
  cursor: pointer;
  white-space: nowrap;
  transition: color 0.2s, border-color 0.2s;
  -webkit-tap-highlight-color: transparent;
}
.cat-pill.active {
  color: #EFC695;
  border-bottom-color: #CCA168;
}

/* ════ STATE ════ */
.state {
  min-height: 40vh;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  gap: 14px; color: #685746;
  font-size: 14px; letter-spacing: 1px; padding: 24px;
}
.err { color: #f4a0a0; }
.loader {
  width: 32px; height: 32px;
  border: 2px solid rgba(204,161,104,0.15);
  border-top-color: #CCA168;
  border-radius: 50%;
  animation: spin 0.9s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* ════ MAIN ════ */
.main {
  max-width: 540px;
  margin: 0 auto;
  padding: 0 0 80px;
}

/* ── Kategori ── */
.kat { padding-top: 10px; }
.kat-head {
  display: flex; align-items: center; justify-content: space-between;
  padding: 22px 16px 12px;
}
.kat-name {
  font-size: 11px; letter-spacing: 4px; text-transform: uppercase;
  color: #CCA168; font-weight: 600;
}
.kat-cnt { font-size: 11px; color: #3D2F23; letter-spacing: 1px; }
.kat-empty { color: #3D2F23; font-size: 13px; padding: 8px 16px 20px; }

/* ════ GRID 2 KOLOM ════ */
.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  padding: 0 12px;
}

/* ════ CARD ════ */
.card {
  border-radius: 16px;
  overflow: hidden;
  background: linear-gradient(170deg, #141927, #0F131E);
  border: 1px solid rgba(104,87,70,0.3);
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  /* GPU layer untuk performa animasi */
  will-change: transform, box-shadow;
  transition: transform 0.18s cubic-bezier(.34,1.56,.64,1), box-shadow 0.18s ease, border-color 0.18s;
}
.card:not(.habis):hover {
  transform: translateY(-3px) scale(1.01);
  box-shadow: 0 12px 36px rgba(0,0,0,0.45), 0 0 0 1px rgba(204,161,104,0.12);
  border-color: rgba(204,161,104,0.4);
}
/* Press / tap feedback */
.card.pressed:not(.habis) {
  transform: scale(0.96);
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
}
.card.habis {
  opacity: 0.42;
  filter: grayscale(0.5);
  cursor: default;
}

/* Foto — BESAR, 3:2 ratio */
.card-foto {
  position: relative;
  width: 100%;
  aspect-ratio: 3 / 2;
  overflow: hidden;
  background: #090E18;
}
.card-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}
.card:not(.habis):hover .card-img,
.card.pressed:not(.habis) .card-img {
  transform: scale(1.08);
}
.card-no-foto {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #3D2F23;
  background: linear-gradient(135deg, #090E18, #0F131E);
}

/* Gradient di bawah foto supaya price terbaca */
.card-gradient {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    transparent 40%,
    rgba(9,14,24,0.7) 100%
  );
  pointer-events: none;
}

/* Price pill di pojok kanan bawah foto */
.card-price {
  position: absolute;
  bottom: 8px;
  right: 8px;
  background: rgba(9,14,24,0.88);
  border: 1px solid rgba(239,198,149,0.3);
  border-radius: 100px;
  padding: 3px 10px;
  font-size: 11px;
  font-weight: 700;
  color: #EFC695;
  letter-spacing: 0.3px;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
}

/* Ribbon habis */
.card-ribbon {
  position: absolute;
  top: 10px;
  left: -20px;
  width: 88px;
  text-align: center;
  transform: rotate(-45deg);
  background: rgba(50,15,15,0.92);
  color: #f4a0a0;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 4px 0;
  border-top: 1px solid rgba(220,80,80,0.35);
  border-bottom: 1px solid rgba(220,80,80,0.35);
}

/* Status dot pojok kiri atas foto */
.card-dot {
  position: absolute;
  top: 9px;
  left: 9px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  border: 1.5px solid rgba(9,14,24,0.7);
}
.dot-on  {
  background: #6ee7b7;
  box-shadow: 0 0 8px rgba(110,231,183,0.7);
  animation: pulse-dot 2s ease-in-out infinite;
}
.dot-off { background: #3D2F23; }
@keyframes pulse-dot {
  0%, 100% { box-shadow: 0 0 6px rgba(110,231,183,0.6); }
  50%       { box-shadow: 0 0 14px rgba(110,231,183,0.9); }
}

/* Body kartu */
.card-body {
  padding: 10px 11px 12px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.card-name {
  font-size: 13px;
  font-weight: 700;
  color: #DDB481;
  line-height: 1.3;
  /* max 2 baris */
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.card-desc {
  font-size: 11px;
  color: #685746;
  line-height: 1.5;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* ════ FOOTER ════ */
.footer {
  text-align: center;
  padding: 32px 16px 28px;
  display: flex; flex-direction: column; align-items: center; gap: 8px;
  border-top: 1px solid rgba(104,87,70,0.15);
}
.footer-ico   { color: #3D2F23; }
.footer-brand { font-size: 13px; letter-spacing: 3px; text-transform: uppercase; color: #685746; }
.footer-sub   { font-size: 11px; color: #3D2F23; }

/* ════ RESPONSIVE ════ */
@media (min-width: 420px) {
  .card-name { font-size: 14px; }
  .card-price { font-size: 12px; padding: 4px 11px; }
}
@media (min-width: 540px) {
  .grid { gap: 14px; padding: 0 16px; }
}
</style>
