<template>
  <section class="py-10 px-4 border-y border-slate-200">
    <div class="max-w-5xl mx-auto">
      <p class="text-center text-slate-500 text-xs font-semibold tracking-widest uppercase mb-6">Analyzing Your Character DNA</p>
      <div class="flex items-center gap-0">
        <template v-for="(step, i) in steps" :key="step.id">
          <!-- Step -->
          <div class="flex flex-col items-center flex-shrink-0" style="min-width: 80px;">
            <div
              class="w-9 h-9 rounded-full flex items-center justify-center text-sm font-bold transition-all duration-500 border-2"
              :class="i <= activeStep
                ? 'bg-pink-500 border-pink-500 text-white shadow-[0_0_15px_rgba(236,72,153,0.6)]'
                : 'bg-slate-100 border-slate-200 text-slate-400'"
            >
              <span v-if="i < activeStep">✓</span>
              <span v-else>{{ i + 1 }}</span>
            </div>
            <p class="text-center text-[10px] mt-2 leading-tight max-w-[70px]"
               :class="i <= activeStep ? 'text-pink-500 font-semibold' : 'text-slate-400'">
              {{ step.label }}
            </p>
          </div>
          <!-- Connector -->
          <div v-if="i < steps.length - 1" class="flex-1 h-0.5 mx-1 relative overflow-hidden" style="min-width: 20px;">
            <div class="absolute inset-0 bg-slate-200 rounded-full"></div>
            <div
              class="absolute inset-y-0 left-0 bg-gradient-to-r from-pink-500 to-pink-400 rounded-full transition-all duration-700"
              :style="{ width: i < activeStep ? '100%' : '0%' }"
            ></div>
          </div>
        </template>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const steps = [
  { id: 1, label: 'Collecting Data' },
  { id: 2, label: 'Analyzing Traits' },
  { id: 3, label: 'Matching Characters' },
  { id: 4, label: 'Measuring Vibe Match' },
  { id: 5, label: 'Final Verdict' },
];

const activeStep = ref(0);

onMounted(() => {
  // Animate the progress bar filling up on load
  let step = 0;
  const interval = setInterval(() => {
    if (step < steps.length - 1) {
      step++;
      activeStep.value = step;
    } else {
      clearInterval(interval);
    }
  }, 600);
});
</script>