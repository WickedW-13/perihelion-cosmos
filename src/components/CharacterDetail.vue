<template>
  <div class="w-full animate-fade-in-up">
    <!-- Top Navigation -->
    <button @click="$emit('back')" class="mb-8 inline-flex items-center gap-2 px-6 py-3 bg-white rounded-full font-bold text-slate-600 shadow-sm border border-pink-100 hover:text-pink-500 hover:border-pink-300 hover:shadow-md transition-all">
      <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
      </svg>
      Back to all characters
    </button>

    <!-- 3-Column Layout -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 lg:gap-8">
      
      <!-- Column 1: Polaroid Image -->
      <div class="bg-white rounded-[2rem] p-6 lg:p-8 shadow-sm border border-pink-100 flex flex-col items-center">
        <div class="w-full aspect-square rounded-[1.5rem] overflow-hidden bg-pink-50 relative group">
          <img 
            v-if="character.image" 
            :src="character.image" 
            :alt="character.name"
            class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" 
            :style="{ objectPosition: character.imagePosition || 'center center' }" 
          />
          <div v-else class="w-full h-full flex flex-col items-center justify-center bg-gradient-to-br" :class="character.color">
            <span class="text-6xl lg:text-8xl">{{ character.emoji }}</span>
          </div>
        </div>
      </div>

      <!-- Column 2: Character Details & Traits List -->
      <div class="bg-white rounded-[2rem] p-8 shadow-sm border border-pink-100 flex flex-col gap-8">
        <div>
          <h2 class="text-3xl lg:text-4xl font-black text-slate-800 leading-tight" style="font-family: 'Playfair Display', serif;">
            {{ index }}. {{ character.name }}
          </h2>
          <p class="text-pink-500 text-base lg:text-lg font-bold tracking-wider uppercase mt-1">{{ character.show }}</p>
        </div>

        <div class="flex-1">
          <h4 class="text-sm font-black text-slate-800 mb-5 uppercase tracking-wider">Why you remind me of them:</h4>
          <ul class="space-y-4">
            <li v-for="(reason, i) in character.reasons" :key="i" class="flex items-start gap-3">
              <svg class="w-5 h-5 text-pink-400 flex-shrink-0 mt-0.5" viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
              </svg>
              <span class="text-base font-medium text-slate-600 leading-relaxed">{{ reason }}</span>
            </li>
          </ul>
        </div>

        <!-- Rating Box -->
        <div class="mt-auto pt-6 flex items-center justify-between bg-emerald-50/50 p-5 rounded-2xl border border-emerald-100/50">
          <span class="text-xs font-black text-slate-600 uppercase tracking-widest">Rating</span>
          <div class="flex flex-col items-end gap-1.5">
            <div class="flex gap-1 text-emerald-400">
               <svg v-for="n in 5" :key="n" class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                 <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
               </svg>
            </div>
            <span class="text-[11px] font-bold text-slate-500 tracking-wide">{{ character.trait }}</span>
          </div>
        </div>
      </div>

      <!-- Column 3: Progress & Paragraph -->
      <div class="flex flex-col gap-6">
        <div class="bg-white rounded-[2rem] p-8 shadow-sm border border-pink-100 flex flex-col gap-6 flex-1">
          
          <!-- Analysis Progress -->
          <div>
            <div class="flex justify-between items-center mb-3">
              <span class="text-xs font-black text-slate-800 uppercase tracking-widest">Analysis Progress 🎉</span>
              <span class="text-xs font-bold text-pink-500">{{ index }} / 10 Analyzed</span>
            </div>
            <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
              <div 
                class="h-full bg-pink-400 transition-all duration-1000 ease-out"
                :style="{ 
                  width: `${(index / 10) * 100}%`,
                  backgroundImage: 'repeating-linear-gradient(45deg, rgba(255,255,255,0.3) 0px, rgba(255,255,255,0.3) 8px, transparent 8px, transparent 16px)'
                }"
              ></div>
            </div>
          </div>

          <p class="text-xs font-black text-slate-500 uppercase tracking-widest">100% Girlfriend. 0% Fictional Character.</p>

          <!-- So what does this mean Box -->
          <div class="bg-pink-50 rounded-2xl p-6 flex-1 border border-pink-100/50 shadow-inner flex flex-col">
            <h4 class="text-sm font-black text-slate-800 mb-4 uppercase tracking-widest text-center">So what does this mean?</h4>
            <p class="text-slate-600 text-sm leading-loose text-center italic">
              {{ character.description }}
            </p>
          </div>
        </div>

        <!-- Next / Final Action -->
        <button 
          v-if="index < 10"
          @click="$emit('next')"
          class="w-full py-5 rounded-[2rem] bg-gradient-to-r from-pink-400 to-sky-400 hover:from-pink-500 hover:to-sky-500 text-white font-black text-lg transition-all duration-300 shadow-lg shadow-pink-500/30 transform hover:-translate-y-1"
        >
          See Next Character ✨
        </button>
        <button 
          v-else
          @click="$emit('finish')"
          class="w-full py-5 rounded-[2rem] bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-600 hover:to-rose-600 text-white font-black text-lg transition-all duration-300 shadow-lg shadow-pink-500/30 transform hover:-translate-y-1"
        >
          See Final Results 💖
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
defineProps({
  character: {
    type: Object,
    required: true
  },
  index: {
    type: Number,
    required: true
  }
});

defineEmits(['back', 'next', 'finish']);
</script>
