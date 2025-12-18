<script setup>
import GameCanvas from './components/GameCanvas.vue'
import GameUI from './components/GameUI.vue'
import { ref, watch } from 'vue'

const gameState = ref('start') // start, playing, paused, gameover, win
const currentLevel = ref(1)
const score = ref(0)
const life = ref(3)
const requiredScore = ref(50)

// 监听生命值变化，当生命值耗尽时游戏结束
watch(() => life.value, (newLife) => {
  if (newLife <= 0) {
    gameState.value = 'gameover'
  }
})

// 处理关卡通过
const handleLevelClear = () => {
  // 只有当生命值大于0时才能进入下一关
  if (life.value > 0) {
    if (currentLevel.value < 3) {
      currentLevel.value++
    } else {
      gameState.value = 'win'
    }
  } else {
    gameState.value = 'gameover'
  }
}
</script>

<template>
  <div class="game-container">
    <div v-if="gameState === 'start'" class="start-screen">
      <h1 class="pixel-title">校园生存大冒险</h1>
      <p class="game-desc">收集学分，躲避迟到，完成学业！</p>
      <button class="pixel-btn" @click="gameState = 'playing'">开始游戏</button>
    </div>

    <div v-if="gameState === 'playing' || gameState === 'paused'" class="game-screen">
      <GameUI :score="score" :life="life" :level="currentLevel" :gameState="gameState" @toggle-pause="gameState = gameState === 'paused' ? 'playing' : 'paused'" />
      <GameCanvas :gameState="gameState" :currentLevel="currentLevel" @update-score="score += $event" @update-life="life += $event" @level-clear="handleLevelClear" />
    </div>

    <div v-if="gameState === 'gameover'" class="gameover-screen">
      <h1 class="pixel-title">游戏结束</h1>
      <p class="final-score">最终得分: {{ score }}</p>
      <button class="pixel-btn" @click="score = 0; life = 3; currentLevel = 1; gameState = 'playing'">重新开始</button>
    </div>

    <div v-if="gameState === 'win'" class="win-screen">
      <h1 class="pixel-title">恭喜毕业！</h1>
      <p class="final-score">最终得分: {{ score }}</p>
      <button class="pixel-btn" @click="score = 0; life = 3; currentLevel = 1; gameState = 'playing'">重新游玩</button>
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Courier New', monospace;
  background: linear-gradient(180deg, #87CEEB 0%, #98D8C8 100%);
  overflow: hidden;
}

.game-container {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.start-screen, .gameover-screen, .win-screen {
  text-align: center;
  background: rgba(255, 255, 255, 0.9);
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.pixel-title {
  font-size: 2.5rem;
  color: #333;
  text-shadow: 2px 2px 0 #fff, 4px 4px 0 #666;
  margin-bottom: 20px;
}

.game-desc {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 30px;
}

.final-score {
  font-size: 1.5rem;
  color: #333;
  margin-bottom: 30px;
}

.pixel-btn {
  font-family: 'Courier New', monospace;
  font-size: 1.2rem;
  padding: 15px 30px;
  background: #4CAF50;
  color: white;
  border: 4px solid #388E3C;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.1s;
  box-shadow: 0 4px 0 #2E7D32;
}

.pixel-btn:hover {
  background: #66BB6A;
}

.pixel-btn:active {
  box-shadow: 0 2px 0 #2E7D32;
  transform: translateY(2px);
}

.game-screen {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>

<style scoped>
@media (max-width: 768px) {
  .game-container {
    padding: 10px;
  }

  .start-screen, .gameover-screen, .win-screen {
    padding: 20px;
    margin: 10px;
  }

  .pixel-title {
    font-size: 1.8rem;
  }

  .game-desc {
    font-size: 1rem;
  }

  .final-score {
    font-size: 1.2rem;
  }

  .pixel-btn {
    font-size: 1rem;
    padding: 12px 24px;
  }
}

@media (max-width: 480px) {
  .game-container {
    padding: 5px;
  }

  .start-screen, .gameover-screen, .win-screen {
    padding: 15px;
    margin: 5px;
  }

  .pixel-title {
    font-size: 1.5rem;
  }

  .game-desc {
    font-size: 0.9rem;
  }

  .final-score {
    font-size: 1rem;
  }

  .pixel-btn {
    font-size: 0.9rem;
    padding: 10px 20px;
  }
}
</style>
