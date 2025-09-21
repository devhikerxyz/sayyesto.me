<script setup lang="ts">
import sadGif from '../assets/sad.gif'
import { ref, onMounted } from 'vue'

const moveButton = ref(false)
const buttonPosition = ref({ x: 0, y: 0 })
const buttonVisible = ref(false)

onMounted(() => {
  // 延迟显示按钮，增加戏剧性
  setTimeout(() => {
    buttonVisible.value = true
  }, 1500)
})

const handleMouseMove = (event: MouseEvent) => {
  if (!buttonVisible.value) return
  
  const button = document.getElementById('accept-button')
  if (!button) return
  
  const buttonRect = button.getBoundingClientRect()
  const mouseX = event.clientX
  const mouseY = event.clientY
  
  // 计算鼠标与按钮的距离
  const distX = mouseX - (buttonRect.left + buttonRect.width / 2)
  const distY = mouseY - (buttonRect.top + buttonRect.height / 2)
  const distance = Math.sqrt(distX * distX + distY * distY)
  
  // 当鼠标靠近按钮时，按钮逃跑
  if (distance < 100) {
    const screenWidth = window.innerWidth
    const screenHeight = window.innerHeight
    
    // 计算新位置，避免出界
    const newX = Math.max(0, Math.min(screenWidth - buttonRect.width, buttonPosition.value.x + distX * 0.5))
    const newY = Math.max(0, Math.min(screenHeight - buttonRect.height, buttonPosition.value.y + distY * 0.5))
    
    buttonPosition.value = { x: newX, y: newY }
  }
}

const handleAccept = () => {
  window.location.reload() // 重新开始邀请流程
}</script>

<template>
  <div class="w-screen h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FFF5F5] to-[#E6F7FF]" @mousemove="handleMouseMove">
    <h1 class="text-4xl font-bold mb-6 text-[#4A6FA5] animate-pulse">啊哦... 我好伤心 😢</h1>
    <img :src="sadGif" alt="sad" class="max-h-[50vh] object-contain mb-8 animate-bounce" />
    <p class="text-xl text-[#4A6FA5] mb-12">要不要再考虑一下下？求你了～🥺</p>
    
    <div v-if="buttonVisible" 
         id="accept-button" 
         class="fixed px-6 py-3 bg-gradient-to-r from-[#FF6B6B] to-[#FF8E8E] text-white font-bold rounded-full cursor-pointer transition-all duration-300 transform hover:scale-105 hover:shadow-lg"
         :style="{ left: buttonPosition.x + 'px', top: buttonPosition.y + 'px' }"
         @click="handleAccept">
      我改主意了！一起出去吧！💕
    </div>
  </div>
</template>

<style scoped>
/* 添加一些动画效果 */
@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
  100% { transform: translateY(0px); }
}

img {
  animation: float 3s ease-in-out infinite;
}
</style>