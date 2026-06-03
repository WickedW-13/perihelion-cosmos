<template>
  <article 
    class="bg-white rounded-[2rem] p-4 overflow-hidden shadow-sm border border-pink-200 transition-all duration-500 flex flex-col hover:shadow-xl hover:-translate-y-2 hover:border-pink-400 relative group cursor-pointer animate-bob" 
    :style="{ animationDelay: `${(index % 5) * 0.3}s` }" 
    @click="$emit('reveal')"
  >
    
    <!-- Image Header -->
    <div class="relative w-full aspect-square overflow-hidden rounded-[1.5rem] bg-pink-50">
      <div class="absolute top-4 left-4 z-10 w-12 h-12 bg-white/90 backdrop-blur rounded-full flex items-center justify-center text-xl font-black text-pink-500 shadow-sm border border-pink-100">
        {{ index }}
      </div>
      
      <img
        v-if="character.image"
        :src="character.image"
        :alt="character.name"
        class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
        :style="{ objectPosition: character.imagePosition || 'center center' }"
      />
      <div v-else class="w-full h-full flex flex-col items-center justify-center relative bg-gradient-to-br" :class="character.color">
        <div class="relative text-center">
          <div class="text-7xl mb-2">{{ character.emoji }}</div>
        </div>
      </div>
    </div>

    <!-- Details -->
    <div class="pt-6 pb-4 px-2 text-center flex-1 flex flex-col">
      <h3 class="font-black text-slate-800 text-2xl leading-tight mb-2" style="font-family: 'Playfair Display', serif;">
        {{ character.name }}
      </h3>
      <p class="text-pink-500 font-bold text-xs uppercase tracking-widest">{{ character.show }}</p>
      
      <div class="mt-auto pt-6">
         <span class="inline-flex items-center justify-center bg-pink-50 text-pink-500 text-[10px] font-black uppercase tracking-widest px-4 py-2 rounded-full border border-pink-100 group-hover:bg-pink-500 group-hover:text-white transition-colors duration-300">
           Reveal Details
         </span>
      </div>
    </div>

  </article>
</template>

<script setup>
defineProps({
  character: {
    type: Object,
    required: true,
  },
  index: {
    type: Number,
    required: true,
  }
});

defineEmits(['reveal']);
</script>

<style scoped>
@keyframes bob {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-8px);
  }
}

.animate-bob {
  animation: bob 4s ease-in-out infinite;
}
</style>