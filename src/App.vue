<script setup lang="ts">
import { ref } from 'vue'
import InvitePage from './components/InvitePage.vue'
import RejectPage from './components/RejectPage.vue'
import AcceptPage from './components/AcceptPage.vue'

const isSad = ref(false)
const isAccepted = ref(false)

const handleReject = () => {
  isSad.value = true
}

const handleAccept = () => {
  isAccepted.value = true
}
</script>

<template>
  <div class="w-screen h-screen bg-[#FFF5F5]">
    <InvitePage v-if="!isSad && !isAccepted" @accept="handleAccept" @reject="handleReject" />
    <RejectPage v-else-if="isSad" />
    <AcceptPage v-else />
  </div>
</template>

<style scoped>
.custom-button {
  font-size: 0.9rem !important;
  border-radius: 20px !important;
  padding: 0 24px !important;
  color: #FF6B6B !important;
  background-color: #FFE3E3 !important;
  border: none !important;
  transition: all 0.3s ease !important;
}

.custom-button:hover {
  background-color: #FFC9C9 !important;
  border: none !important;
  box-shadow: none !important;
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
