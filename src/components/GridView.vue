<template>
  <section id="grid-view-section" class="py-16 px-4">
    <div class="max-w-7xl mx-auto">
      
      <!-- Grid View -->
      <div v-if="!selectedCharacter">
        <div class="text-center mb-16 max-w-2xl mx-auto">
          <h2 class="text-4xl md:text-5xl font-black text-slate-800 mb-4" style="font-family: 'Playfair Display', serif;">Your 10 Character Matches 💖</h2>
          <p class="text-slate-600 text-lg">I put together this list of characters because they capture your exact vibe. Prepare to feel incredibly seen.</p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 md:gap-10">
          <CharacterCard
            v-for="(character, idx) in characters"
            :key="character.id"
            :character="character"
            :index="idx + 1"
            class="animate-fade-in-up"
            @reveal="selectCharacter(character, idx + 1)"
          />
        </div>
      </div>

      <!-- Detail View -->
      <div v-else class="animate-fade-in-up">
        <CharacterDetail 
          :character="selectedCharacter.character" 
          :index="selectedCharacter.index" 
          @back="selectedCharacter = null"
          @next="selectNextCharacter"
          @finish="scrollToFooter"
        />
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';
import CharacterCard from './CharacterCard.vue';
import CharacterDetail from './CharacterDetail.vue';
import { characters } from '../data/characters.js';

const selectedCharacter = ref(null);

function selectCharacter(character, index) {
  selectedCharacter.value = { character, index };
  
  // Scroll to the top of the detail section so the user can see the new character without jumping to the site header
  setTimeout(() => {
    document.getElementById('grid-view-section')?.scrollIntoView({ behavior: 'smooth' });
  }, 10);
}

function selectNextCharacter() {
  if (selectedCharacter.value && selectedCharacter.value.index < characters.length) {
    const nextIndex = selectedCharacter.value.index; // 0-based is index, so next character is at nextIndex
    const nextChar = characters[nextIndex];
    selectCharacter(nextChar, nextIndex + 1);
  }
}

function scrollToFooter() {
  document.getElementById('footer-verdict')?.scrollIntoView({ behavior: 'smooth' });
}
</script>