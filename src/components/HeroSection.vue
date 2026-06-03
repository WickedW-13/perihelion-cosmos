<template>
  <section class="hero-bg pt-32 pb-20 px-4 relative overflow-hidden">
    <!-- Decorative background orbs -->
    <div class="absolute top-20 left-10 w-72 h-72 bg-blue-500/5 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute bottom-10 right-10 w-96 h-96 bg-sky-500/5 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto flex flex-col lg:flex-row items-center gap-12 lg:gap-20">
      <!-- Text content -->
      <div class="flex-1 text-center lg:text-left animate-fade-in-up">
        <div class="inline-flex items-center gap-2 bg-pink-500/10 border border-pink-500/20 rounded-full px-4 py-2 mb-6">
          <span class="text-pink-600 text-xs font-semibold tracking-widest uppercase">A Love Letter in Code</span>
          <span>💖</span>
        </div>
        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black leading-tight mb-4 text-transparent bg-clip-text bg-gradient-to-r from-pink-500 to-sky-400" style="font-family: 'Playfair Display', serif;">
          10 Fictional Characters That Basically Sum Up My Girlfriend
        </h1>
        <p class="text-slate-700 text-lg mt-6 max-w-xl leading-relaxed">
          Fictional characters who carry little pieces of you in them.
        </p>
        <div class="flex flex-wrap gap-4 mt-8 justify-center lg:justify-start">
          <div class="flex items-center gap-2 text-slate-500 text-sm">
            <span class="text-pink-400">✦</span>
            <span>10 Characters</span>
          </div>
          <div class="flex items-center gap-2 text-slate-500 text-sm">
            <span class="text-pink-400">✦</span>
            <span>Infinite Green Flags</span>
          </div>
          <div class="flex items-center gap-2 text-slate-500 text-sm">
            <span class="text-pink-400">✦</span>
            <span>1 Irreplaceable Person</span>
          </div>
        </div>
      </div>

      <!-- Polaroid -->
      <div class="flex-shrink-0 flex items-center justify-center">
        <div class="animate-float relative">
          <!-- Shadow glow -->
          <div class="absolute inset-0 bg-pink-400/20 blur-2xl rounded-3xl scale-110 pointer-events-none"></div>
          <!-- Polaroid frame -->
          <div class="relative bg-white p-3 pb-10 shadow-2xl" style="transform: rotate(-3deg); width: 220px;">
            <div class="w-full aspect-square bg-pink-50 flex items-center justify-center overflow-hidden">
              <img src="/characters/my_fav_person.png" alt="My Favorite Person" class="w-full h-full object-cover object-center" />
            </div>
            <div class="mt-3 text-center">
              <p class="text-slate-800 text-xs font-medium tracking-widest" style="font-family: 'Playfair Display', serif;">My Favorite Person</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
// HeroSection component
</script>