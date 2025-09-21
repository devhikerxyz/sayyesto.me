<script setup lang="ts">
import { NButton } from 'naive-ui'
import pleaseGif from '../assets/please.gif'

defineEmits(['accept', 'reject'])
</script>

<template>
  <div class="flex flex-col items-center">
    <h1 class="text-3xl font-bold mt-20 mb-8 text-[#4A6FA5]">周末要不要一起出去玩呀？✨</h1>
    <div class="flex gap-4 mb-8">
      <n-button tertiary class="custom-button custom-primary" @click="$emit('accept')">好啊，我也正想出去玩呢 💕</n-button>
      <n-button tertiary class="custom-button custom-error" @click="$emit('reject')">这周末可能没空... 😅</n-button>
    </div>
    <div class="w-4/5 h-96 flex items-center justify-center">
      <img :src="pleaseGif" alt="please" class="max-h-full object-contain" />
    </div>
  </div>
</template>

<style scoped>
.custom-button {
  font-size: 0.9rem !important;
  border-radius: 20px !important;
  padding: 0 24px !important;
  color: #4A6FA5 !important;
  background-color: #F0F8FF !important;
  border: none !important;
  transition: all 0.3s ease !important;
}

.custom-button:hover {
  background-color: #E6F7FF !important;
  border: none !important;
  box-shadow: 0 4px 12px rgba(74, 111, 165, 0.2) !important;
  transform: translateY(-2px);
}

.custom-primary {
  color: #FF6B6B !important;
  background-color: #FFE3E3 !important;
}

.custom-primary:hover {
  background-color: #FFC9C9 !important;
  box-shadow: 0 4px 12px rgba(255, 107, 107, 0.2) !important;
}

.custom-button:focus {
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
}

.custom-button:active {
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
}

:deep(.n-button) {
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
}

:deep(.n-button:focus) {
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
}

:deep(.n-button:hover) {
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
}
</style>