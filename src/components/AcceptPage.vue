<script setup lang="ts">
import pleaseGif from '../assets/please.gif'
import { ref } from 'vue'

const emit = defineEmits(['food-selection'])

// 定义日期选项（未来7天）
const today = new Date()
const dateOptions = []
for (let i = 0; i < 7; i++) {
  const date = new Date(today)
  date.setDate(today.getDate() + i)
  const dayName = ['周日', '周一', '周二', '周三', '周四', '周五', '周六'][date.getDay()]
  const month = date.getMonth() + 1
  const day = date.getDate()
  dateOptions.push({
    id: i,
    label: `${month}月${day}日 ${dayName}`,
    date
  })
}

// 定义时间段选项
const timeOptions = [
  { id: 1, label: '上午' },
  { id: 2, label: '下午' },
  { id: 3, label: '晚上' }
]

// 选中的日期和时间
const selectedDate = ref<number | null>(null)
const selectedTime = ref<number | null>(null)

// 处理下一步按钮点击
const handleNextStep = () => {
  emit('food-selection')
}
</script>

<template>
  <div class="w-screen h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FFF5F5] to-[#E6F7FF] p-4">
    <h1 class="text-4xl font-bold mb-6 text-[#4A6FA5] animate-pulse">谢谢你愿意和我一起出去玩 💖</h1>
    
    <!-- 简洁的时间选择卡片 -->
    <div class="w-full max-w-md bg-white rounded-xl shadow-lg p-6">
      <h2 class="text-xl font-semibold mb-6 text-center text-[#4A6FA5]">请选择你有空的时间吧~</h2>
      
      <!-- 日期选择卡片 -->
      <div class="mb-4">
        <div class="grid grid-cols-3 gap-2">
          <button 
            v-for="option in dateOptions" 
            :key="option.id"
            @click="selectedDate = option.id"
            :class="[ 
              'py-3 px-3 rounded-lg text-center transition-all duration-300 text-sm',
              selectedDate === option.id 
                ? 'bg-[#F0F8FF] border-2 border-[#4A6FA5] text-[#4A6FA5] font-medium shadow-md' 
                : 'bg-gray-100 hover:bg-gray-200 text-gray-700'
            ]"
          >
            {{ option.label }}
          </button>
        </div>
      </div>
      
      <!-- 时间段选择卡片 -->
      <div class="mb-6">
        <div class="grid grid-cols-3 gap-2">
          <button 
            v-for="option in timeOptions" 
            :key="option.id"
            @click="selectedTime = option.id"
            :class="[ 
              'py-3 px-3 rounded-lg text-center transition-all duration-300',
              selectedTime === option.id 
                ? 'bg-[#F0F8FF] border-2 border-[#4A6FA5] text-[#4A6FA5] font-medium shadow-md' 
                : 'bg-gray-100 hover:bg-gray-200 text-gray-700'
            ]"
          >
            {{ option.label }}
          </button>
        </div>
      </div>
      
      <!-- 下一步按钮 -->
      <div v-if="selectedDate !== null && selectedTime !== null" class="mt-6 text-center">
        <button 
          @click="handleNextStep"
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
  50% { transform: translateY(-10px); }
  100% { transform: translateY(0px); }
}

h1 {
  animation: float 3s ease-in-out infinite;
}

/* 为按钮添加过渡动画 */
button {
  transition: all 0.3s ease;
}
</style>