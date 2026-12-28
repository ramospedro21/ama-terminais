<script setup lang="ts">
useSeoMeta({
  title: 'Atualização anual de tarifas | 2027 | Ama Terminais',
  description:
    'Comunicado aos clientes: a tabela de serviços da AMA Terminais será atualizada em 15,10%, com vigência a partir de 1º de janeiro de 2027.'
})
</script>

<template>
  <Header />

  <main>
    <!-- TOPO -->
    <section class="bg-[#000738] text-white pt-40 pb-20">
      <div class="max-w-7xl mx-auto px-6">
        <span class="block text-xl md:text-2xl font-extrabold uppercase tracking-wide animate-fade-up">
          Comunicado aos clientes
        </span>
        <h1 class="mt-2 text-4xl sm:text-5xl md:text-6xl font-extrabold italic leading-tight animate-fade-up delay-150">
          Atualização anual de tarifas | 2027
        </h1>
        <div class="w-14 h-[2px] bg-white mt-5 opacity-90" />
      </div>
    </section>

    <!-- COMUNICADO -->
    <section class="bg-white py-20">
      <div class="max-w-3xl mx-auto px-6">
        <article class="space-y-6 text-[#000738] text-lg leading-relaxed text-justify hyphens-auto">
          <p>Prezados clientes,</p>

          <p>
            A tabela de serviços da AMA Terminais será atualizada em
            <span class="font-extrabold italic">15,10%</span>, com vigência a partir de
            <span class="font-extrabold italic">1º de janeiro de 2027</span>.
          </p>

          <p>
            A revisão anual considera os desdobramentos da Reforma Tributária, as
            perspectivas de alterações na legislação trabalhista, especialmente
            relacionadas à escala 6x1, as oscilações do mercado de petróleo e as
            incertezas quanto à política de subsídios ao diesel. Somam-se a esse cenário
            a evolução dos custos de mão de obra, manutenção, insumos e adequações às
            exigências regulatórias do setor portuário.
          </p>

          <p>
            Nosso compromisso permanece voltado à excelência operacional, à segurança das
            cargas e à agilidade dos serviços, buscando oferecer uma experiência cada vez
            mais eficiente aos nossos clientes.
          </p>

          <p>
            Agradecemos pela parceria ao longo de 2026 e contamos com a sua confiança para
            mais um ano. Nossa equipe permanece disponível para esclarecimentos e consulta
            à nova tabela.
          </p>

          <p class="font-extrabold">AMA Terminais</p>
        </article>

        <!-- CONTATO -->
        <div class="mt-12 pt-10 border-t-2 border-[#000738]">
          <ul class="space-y-5 text-[#000738]">
            <li class="flex items-center gap-5">
              <span class="iconBubble">
                <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M4 6h16v12H4z" />
                  <path d="m4 7 8 6 8-6" />
                </svg>
              </span>
              <a class="text-lg md:text-xl hover:underline break-all" href="mailto:atendimento@amaterminais.com.br">
                atendimento@amaterminais.com.br
              </a>
            </li>
            <li class="flex items-center gap-5">
              <span class="iconBubble">
                <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.8 19.8 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.8 19.8 0 0 1 2.11 4.18 2 2 0 0 1 4.09 2h3a2 2 0 0 1 2 1.72c.12.86.31 1.7.57 2.5a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.58-1.12a2 2 0 0 1 2.11-.45c.8.26 1.64.45 2.5.57A2 2 0 0 1 22 16.92z" />
                </svg>
              </span>
              <a class="text-lg md:text-xl hover:underline" href="tel:+554732240831">
                Telefone: (47) 3224-0831
              </a>
            </li>
            <li class="flex items-center gap-5">
              <span class="iconBubble">
                <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z" />
                </svg>
              </span>
              <a class="text-lg md:text-xl hover:underline" href="https://wa.me/5547988173057" target="_blank" rel="noopener noreferrer">
                WhatsApp: (47) 98817-3057
              </a>
            </li>
          </ul>

          <NuxtLink
            to="/"
            class="inline-flex items-center justify-center mt-12 bg-[#000738] text-white px-8 py-3 text-sm font-semibold rounded-full transition-all duration-300 hover:bg-[#02085a]"
          >
            Voltar para o início
          </NuxtLink>
        </div>
      </div>
    </section>
  </main>

  <Footer />
</template>

<style scoped>
.iconBubble {
  width: 46px;
  height: 46px;
  border-radius: 999px;
  background: #000738;
  color: white;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
}
</style>
