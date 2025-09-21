<script setup lang="ts">
import { ref } from 'vue'
import InvitePage from './components/InvitePage.vue'
import RejectPage from './components/RejectPage.vue'
import AcceptPage from './components/AcceptPage.vue'
import FoodSelectionPage from './components/FoodSelectionPage.vue'

const isSad = ref(false)
const isAccepted = ref(false)
const showFoodSelection = ref(false)

const handleReject = () => {
  isSad.value = true
}

const handleAccept = () => {
  isAccepted.value = true
}

const handleFoodSelection = () => {
  showFoodSelection.value = true
}

const goBackToAccept = () => {
  showFoodSelection.value = false
}
</script>

<template>
  <div class="w-screen h-screen bg-gradient-to-br from-[#FFF5F5] to-[#E6F7FF]">
    <InvitePage v-if="!isSad && !isAccepted && !showFoodSelection" @accept="handleAccept" @reject="handleReject" />
    <RejectPage v-else-if="isSad && !showFoodSelection" />
    <AcceptPage v-else-if="isAccepted && !showFoodSelection" @food-selection="handleFoodSelection" />
    <FoodSelectionPage v-else-if="showFoodSelection" @go-back="goBackToAccept" />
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
