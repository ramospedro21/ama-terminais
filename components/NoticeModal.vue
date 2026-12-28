<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'

// Troque a versão sempre que o texto do aviso mudar: quem já fechou verá o novo aviso.
const STORAGE_KEY = 'ama-aviso-v1'

const open = ref(false)

function close() {
  open.value = false
  try { localStorage.setItem(STORAGE_KEY, '1') } catch {}
}

function onKey(e) {
  if (e.key === 'Escape' && open.value) close()
}

watch(open, (v) => {
  document.body.style.overflow = v ? 'hidden' : ''
})

onMounted(() => {
  let seen = false
  try { seen = localStorage.getItem(STORAGE_KEY) === '1' } catch {}
  if (!seen) setTimeout(() => { open.value = true }, 600)
  window.addEventListener('keydown', onKey)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKey)
  document.body.style.overflow = ''
})
</script>

<template>
  <transition name="fade">
    <div
      v-if="open"
      class="fixed inset-0 z-[60] flex items-center justify-center bg-black/60 px-4"
      @click.self="close"
    >
      <div
        role="dialog"
        aria-modal="true"
        aria-labelledby="aviso-titulo"
        class="relative w-full max-w-2xl rounded-[24px] bg-[#000738] text-white p-6 md:p-10 shadow-xl animate-fade-up"
      >
        <button
          type="button"
          aria-label="Fechar aviso"
          class="absolute top-5 right-5 grid h-9 w-9 place-items-center rounded-full border border-white/40 text-white transition hover:bg-white hover:text-[#000738]"
          @click="close"
        >
          <svg viewBox="0 0 24 24" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2.5">
            <path d="M6 6l12 12M18 6L6 18" />
          </svg>
        </button>

        <span class="block text-sm font-extrabold uppercase tracking-wide text-white/70">Aviso</span>
        <h2 id="aviso-titulo" class="mt-2 whitespace-nowrap text-[clamp(1rem,4.4vw,1.875rem)] font-extrabold italic leading-tight">
          Atualização de Tarifas | 2027
        </h2>
        <div class="w-14 h-[2px] bg-white mt-5 mb-6 opacity-90" />

        <p class="text-white/90 text-lg leading-relaxed">
          As novas tabelas de serviços da AMA Terminais entrarão em vigor
          a partir de 1º de janeiro de 2027.
        </p>

        <div class="mt-8 flex flex-col sm:flex-row gap-3">
          <NuxtLink
            to="/avisos"
            class="inline-flex items-center justify-center bg-white text-[#000738] px-8 py-3 text-sm font-semibold rounded-full transition hover:bg-white/80"
            @click="close"
          >
            Acesse o comunicado oficial
          </NuxtLink>
          <button
            type="button"
            class="inline-flex items-center justify-center bg-transparent text-white px-8 py-3 text-sm font-semibold rounded-full border border-white transition hover:bg-white hover:text-[#000738]"
            @click="close"
          >
            Fechar
          </button>
        </div>
      </div>
    </div>
  </transition>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
