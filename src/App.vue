<template>
  <div class="calculator">

    <div class="display">
      <p class="expression">{{ expression || '0' }}</p>
      <p class="result">= {{ result }}</p>
    </div>

    <div class="keypad">
      <button @click="clear"             class="btn func wide">AC</button>
      <button @click="pressButton('%')"  class="btn func">%</button>
      <button @click="pressButton('÷')"  class="btn op">÷</button>

      <button @click="pressButton('7')"  class="btn num">7</button>
      <button @click="pressButton('8')"  class="btn num">8</button>
      <button @click="pressButton('9')"  class="btn num">9</button>
      <button @click="pressButton('×')"  class="btn op">×</button>

      <button @click="pressButton('4')"  class="btn num">4</button>
      <button @click="pressButton('5')"  class="btn num">5</button>
      <button @click="pressButton('6')"  class="btn num">6</button>
      <button @click="pressButton('-')"  class="btn op">－</button>

      <button @click="pressButton('1')"  class="btn num">1</button>
      <button @click="pressButton('2')"  class="btn num">2</button>
      <button @click="pressButton('3')"  class="btn num">3</button>
      <button @click="pressButton('+')"  class="btn op">＋</button>

      <button @click="pressButton('0')"  class="btn num wide-left">0</button>
      <button @click="pressButton('.')"  class="btn num">.</button>
      <button @click="calculate"         class="btn op">=</button>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const expression = ref('')

// 計算邏輯
const result = computed(() => {
  if (!expression.value) return '0'
  try {
    const jsExpr = expression.value
      .replace(/×/g, '*')
      .replace(/÷/g, '/')
    
    // 使用 Function 執行字串運算
    const value = Function('"use strict"; return (' + jsExpr + ')')()
    
    // 處理浮點數精度問題
    return Math.round(value * 1e10) / 1e10
  } catch {
    return '...'
  }
})

// 按下按鈕
function pressButton(value) {
  expression.value = expression.value + value
}

// 清除 (AC)
function clear() {
  expression.value = ''
}

// 按下等於
function calculate() {
  if (result.value !== '...') {
    expression.value = String(result.value)
  }
}
</script>

<style>
/* 全域樣式：確保外層容器佔滿全螢幕並置中 */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  /* 深色背景 */
  background: #121015; 
}

#app {
  height: 100%;
  display: flex;
  justify-content: center; /* 水平置中 */
  align-items: center;     /* 垂直置中 */
}
</style>

<style scoped>
/* 計算機主體 - 極深紫背景 */
.calculator {
  width: 320px;
  background: #1e1a24;
  border-radius: 40px;
  padding: 24px 20px 32px;
  /* 紫色調的陰影 */
  box-shadow: 0 30px 60px rgba(10, 5, 15, 0.5);
  margin: 20px;
}

/* 顯示幕區域 */
.display {
  padding: 12px 8px 20px;
  text-align: right;
  min-height: 110px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.expression {
  color: #e0ddef; /* 淺紫白文字 */
  font-size: 48px;
  font-weight: 200;
  margin: 0;
  line-height: 1.1;
  word-break: break-all;
}

.result {
  color: #8c81a8; /* 中紫灰色 */
  font-size: 22px;
  margin: 6px 0 0;
}

/* 按鍵佈局 */
.keypad {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

/* 按鈕基礎樣式 */
.btn {
  height: 72px;
  border: none;
  border-radius: 50%;
  font-size: 28px;
  font-weight: 300;
  color: white;
  cursor: pointer;
  transition: background-color 0.1s, opacity 0.1s, transform 0.05s;
  outline: none;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 按下時的縮放效果 */
.btn:active {
  opacity: 0.8;
  transform: scale(0.95);
}

/* 1. 數字按鍵 - 深紫 */
.btn.num {
  background: #352d3f;
  color: #f1eeff;
}
.btn.num:hover { background: #453b52; }

/* 2. 運算子按鍵 (op) - 亮紫 */
.btn.op {
  background: #8e44ad; /* 經典紫 */
  color: white;
  font-weight: 400;
}
.btn.op:hover { background: #9b59b6; }

/* 3. 功能按鍵 (func) - 淺紫灰 */
.btn.func {
  background: #a29bfe; /* 柔紫 */
  color: #1e1a24; /* 深色文字 */
  font-weight: 400;
}
.btn.func:hover { background: #b2adff; }


/* 寬度擴展 (AC 與 0) */
.btn.wide, .btn.wide-left {
  grid-column: span 2;
  border-radius: 36px;
  justify-content: flex-start;
  padding-left: 28px;
}
</style>