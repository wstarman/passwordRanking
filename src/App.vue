<script setup lang="ts">
import { ref } from 'vue'
import PasswordChecker from './components/PasswordChecker.vue'
import MixedPasswordChecker from './components/MixedPasswordChecker.vue'

const currentPage = ref<'numeric' | 'mixed'>('numeric')
</script>

<template>
  <div class="app">
    <nav class="page-switch">
      <button :class="{ active: currentPage === 'numeric' }" @click="currentPage = 'numeric'">
        Numeric
      </button>

      <button :class="{ active: currentPage === 'mixed' }" @click="currentPage = 'mixed'">
        Mixed
      </button>
    </nav>

    <PasswordChecker v-if="currentPage === 'numeric'" />
    <MixedPasswordChecker v-else />
  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

.app {
  min-height: 100vh;
}

.page-switch {
  position: fixed;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;

  display: flex;
  gap: 4px;
  padding: 4px;

  background: #e5e5e5;
  border-radius: 10px;
}

.page-switch button {
  border: none;
  border-radius: 7px;
  padding: 10px 22px;

  background: transparent;
  color: #666;
  font-size: 14px;
  cursor: pointer;
}

.page-switch button.active {
  background: white;
  color: #222;
  font-weight: bold;
  box-shadow: 0 1px 4px #00000015;
}
</style>
