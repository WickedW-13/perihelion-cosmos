<template>
  <footer id="footer-verdict" class="bg-gradient-to-b from-transparent to-pink-100 border-t border-pink-200 py-20 px-4">
    <div class="max-w-3xl mx-auto text-center">
      <!-- Verdict label -->
      <div class="inline-flex items-center gap-2 bg-pink-500/10 border border-pink-500/20 rounded-full px-4 py-2 mb-8">
        <span class="text-pink-600 text-xs font-bold tracking-widest uppercase">Final Verdict</span>
      </div>

      <!-- Big glowing heart with Irreplaceable -->
      <div class="relative flex items-center justify-center mb-8">
        <div class="absolute w-40 h-40 bg-pink-500/20 rounded-full blur-3xl animate-pulse"></div>
        <div class="relative flex flex-col items-center justify-center w-36 h-36 rounded-full bg-gradient-to-br from-pink-400 to-sky-400 animate-pulse-glow shadow-[0_0_40px_rgba(236,72,153,0.4)]">
          <span class="text-5xl animate-heartbeat leading-none">🫶</span>
          <span class="text-white text-xs font-black tracking-wide mt-1">Irreplaceable</span>
        </div>
      </div>

      <!-- Title text -->
      <h2 class="text-4xl sm:text-5xl font-black mb-4" style="font-family: 'Playfair Display', serif;">
        <span class="text-slate-800">Irreplaceable</span>
      </h2>
      <p class="text-slate-600 text-lg leading-relaxed max-w-xl mx-auto mb-10">
        You carry something rare, a kindness and warmth that fiction barely captures. 
        You are the main character of my story. Always. 🫶
      </p>

      <!-- 5 hearts rating -->
      <div class="flex justify-center gap-3 mb-10">
        <span v-for="n in 5" :key="n" class="text-3xl animate-heartbeat" :style="{ animationDelay: `${n * 200}ms` }">💖</span>
      </div>

      <!-- Signature -->
      <div class="border-t border-pink-200 pt-8 mt-4">
        <p class="text-slate-500 text-sm">
          Made with 💖 just for you, because you deserve your own cinematic universe.
        </p>
        <p class="text-pink-500/60 text-xs mt-2 font-mono">The Dumb Article</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
// FooterSection component
</script>