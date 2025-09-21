<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits(['go-back'])

// 食物选项（3x3网格，共9个位置）
const foodOptions = [
  { id: 'food1', label: '美食1', image: null },
  { id: 'food2', label: '美食2', image: null },
  { id: 'food3', label: '美食3', image: null },
  { id: 'food4', label: '美食4', image: null },
  { id: 'food5', label: '美食5', image: null },
  { id: 'food6', label: '美食6', image: null },
  { id: 'food7', label: '美食7', image: null },
  { id: 'food8', label: '美食8', image: null },
  { id: 'food9', label: '美食9', image: null }
]

// 选中的食物
const selectedFood = ref<string | null>(null)

// 处理食物选择
const handleFoodSelect = (foodId: string) => {
  selectedFood.value = foodId
}

// 返回上一页
const goBack = () => {
  emit('go-back')
}
</script>

<template>
  <div class="w-screen h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FFF5F5] to-[#E6F7FF] p-4">
    <!-- 返回按钮 -->
    <button 
      @click="goBack"
      class="absolute top-4 left-4 bg-[#4A6FA5] hover:bg-[#3A5A8A] text-white px-4 py-2 rounded-lg transition-all duration-300"
    >
      ← 返回
    </button>
    
    <h1 class="text-4xl font-bold mb-8 text-[#4A6FA5] animate-pulse">选择你想吃的美食吧 🍽️</h1>
    
    <!-- 3x3食物选择网格 -->
    <div class="w-full max-w-2xl bg-white rounded-xl shadow-lg p-6">
      <h2 class="text-xl font-semibold mb-6 text-center text-[#4A6FA5]">请选择你喜欢的美食~</h2>
      
      <div class="grid grid-cols-3 gap-4">
        <div 
          v-for="food in foodOptions" 
          :key="food.id"
          @click="handleFoodSelect(food.id)"
          :class="[
            'p-4 rounded-lg border-2 cursor-pointer transition-all duration-300 hover:shadow-lg',
            selectedFood === food.id 
              ? 'border-[#4A6FA5] bg-[#F0F8FF] scale-105' 
              : 'border-gray-200 bg-white hover:bg-gray-50 hover:border-gray-300'
          ]"
        >
          <!-- 图片占位区域 -->
          <div class="w-full h-32 bg-gray-100 rounded mb-3 flex items-center justify-center">
            <span class="text-gray-400 text-sm">🍽️ 图片占位</span>
          </div>
          
          <p class="text-center font-medium text-[#4A6FA5]">{{ food.label }}</p>
        </div>
      </div>
      
      <!-- 下一步按钮 -->
      <div v-if="selectedFood" class="mt-6 text-center">
        <button 
          class="bg-[#4A6FA5] hover:bg-[#3A5A8A] text-white px-8 py-3 rounded-lg transition-all duration-300 hover:shadow-lg transform hover:-translate-y-1 text-lg font-medium"
        >
          继续 😊
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 添加简单的动画效果 */
@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-8px); }
  100% { transform: translateY(0px); }
}

h1 {
  animation: float 3s ease-in-out infinite;
}

/* 为卡片添加过渡动画 */
div[class*="cursor-pointer"] {
  transition: all 0.3s ease;
}
</style>