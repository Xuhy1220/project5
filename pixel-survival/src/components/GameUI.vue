<script setup>
import { ref } from 'vue'

const props = defineProps({
  score: {
    type: Number,
    required: true
  },
  life: {
    type: Number,
    required: true
  },
  level: {
    type: Number,
    required: true
  },
  gameState: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['toggle-pause'])

const getLevelName = (level) => {
  const names = {
    1: '教学楼',
    2: '食堂',
    3: '图书馆'
  }
  return names[level] || '未知场景'
}
</script>

<template>
  <div class="game-ui">
    <div class="ui-panel">
      <div class="ui-item">
        <span class="ui-label">等级:</span>
        <span class="ui-value">{{ level }} - {{ getLevelName(level) }}</span>
      </div>
      <div class="ui-item">
        <span class="ui-label">学分:</span>
        <span class="ui-value">{{ score }}</span>
      </div>
      <div class="ui-item">
        <span class="ui-label">生命:</span>
        <span class="ui-value">♥ {{ life }}</span>
      </div>
      <button class="pause-btn" @click="emit('toggle-pause')">
        {{ gameState === 'paused' ? '▶' : '⏸' }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.game-ui {
  width: 100%;
  padding: 15px 20px;
  background: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(5px);
}

.ui-panel {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.ui-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.ui-label {
  font-family: 'Courier New', monospace;
  font-size: 1.2rem;
  font-weight: bold;
  color: #fff;
  text-shadow: 2px 2px 0 #000;
}

.ui-value {
  font-family: 'Courier New', monospace;
  font-size: 1.2rem;
  font-weight: bold;
  color: #FFD700;
  text-shadow: 2px 2px 0 #000;
}

.pause-btn {
  font-family: 'Courier New', monospace;
  font-size: 1.5rem;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: 4px solid #fff;
  background: #ff6b6b;
  color: #fff;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 0 #c92a2a;
}

.pause-btn:hover {
  background: #ff8787;
}

.pause-btn:active {
  box-shadow: 0 2px 0 #c92a2a;
  transform: translateY(2px);
}

@media (max-width: 768px) {
  .game-ui {
    padding: 10px 15px;
  }

  .ui-panel {
    gap: 10px;
  }

  .ui-label, .ui-value {
    font-size: 1rem;
  }

  .pause-btn {
    width: 45px;
    height: 45px;
    font-size: 1.3rem;
  }
}
</style>
