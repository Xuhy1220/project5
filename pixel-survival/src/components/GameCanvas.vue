<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  gameState: {
    type: String,
    required: true
  },
  currentLevel: {
    type: Number,
    required: true
  }
})

const emit = defineEmits(['update-score', 'update-life', 'level-clear'])

const canvasRef = ref(null)
const ctx = ref(null)
const gameLoopRef = ref(null)
const playerRef = ref(null)
const itemsRef = ref([])
const obstaclesRef = ref([])
const npcsRef = ref([])
const particlesRef = ref([])
const keysRef = ref({})
const touchStartXRef = ref(0)
const touchStartYRef = ref(0)

// 像素资源懒加载
const pixelResources = ref({
  player: null,
  credit: null,
  mealTicket: null,
  obstacle: null,
  npc: null
})

// 创建像素角色
const createPlayer = () => {
  const canvas = canvasRef.value
  return {
    x: 50,
    y: canvas.height - 100,
    width: 32,
    height: 32,
    speed: 5,
    jumpForce: 0,
    gravity: 0.8,
    onGround: false,
    direction: 1, // 1为右，-1为左
    frame: 0,
    frameCount: 4,
    frameSpeed: 10
  }
}

// 创建道具
const createItems = (level) => {
  const canvas = canvasRef.value
  const items = []
  const itemCount = level === 1 ? 5 : level === 2 ? 8 : 10

  for (let i = 0; i < itemCount; i++) {
    // 随机选择道具类型，包括蓝色方块彩蛋
    let type
    const random = Math.random()
    if (random < 0.45) {
      type = 'credit'
    } else if (random < 0.9) {
      type = 'mealTicket'
  } else if (item.type === 'mealTicket') {
    ctx.value.fillRect(item.x + 3, item.y + 8, 14, 8)
  } else if (item.type === 'blueCube') {
    // 蓝色方块图标
    ctx.value.fillRect(item.x + 2, item.y + 2, 6, 6)
    ctx.value.fillRect(item.x + 12, item.y + 2, 6, 6)
    ctx.value.fillRect(item.x + 2, item.y + 12, 6, 6)
    ctx.value.fillRect(item.x + 12, item.y + 12, 6, 6)
  }
    items.push({
      x: Math.random() * (canvas.width - 50) + 25,
      y: Math.random() * (canvas.height / 2) + 50,
      width: 20,
      height: 20,
      type: type,
      value: type === 'credit' ? 10 : type === 'mealTicket' ? 5 : 20,
      frame: 0,
      frameSpeed: 8
    })
  }

  return items
}

// 创建障碍
const createObstacles = (level) => {
  const canvas = canvasRef.value
  const obstacles = []
  const obstacleCount = level === 1 ? 3 : level === 2 ? 5 : 7

  for (let i = 0; i < obstacleCount; i++) {
    obstacles.push({
      x: Math.random() * (canvas.width - 50) + 25,
      y: Math.random() * (canvas.height / 2) + 50,
      width: 25,
      height: 25,
      type: 'late',
      damage: 1,
      moveSpeed: Math.random() * 2 + 1,
      moveDirection: Math.random() > 0.5 ? 1 : -1
    })
  }

  return obstacles
}

// 创建NPC
const createNPCs = (level) => {
  const canvas = canvasRef.value
  const npcs = []
  const npcCount = level === 1 ? 2 : level === 2 ? 3 : 4

  for (let i = 0; i < npcCount; i++) {
    npcs.push({
      x: Math.random() * (canvas.width - 50) + 25,
      y: Math.random() * (canvas.height / 2) + 50,
      width: 30,
      height: 30,
      type: 'teacher',
      message: getRandomNPCMessage(level),
      interacted: false,
      frame: 0,
      frameSpeed: 6
    })
  }

  return npcs

// 获取随机NPC消息
const getRandomNPCMessage = (level) => {
  const messages = {
    1: [
      '上课要认真听讲哦！',
      '作业要按时完成！',
      '今天的课程很重要！'
    ],
    2: [
      '食堂的饭菜今天很新鲜！',
      '记得按时吃饭，保持体力！',
      '吃饭不要玩手机哦！'
    ],
    3: [
      '图书馆里要保持安静！',
      '多读书，增长知识！',
      '今天的学习效率很高！'
    ]
  }

  const levelMessages = messages[level] || messages[1]
  return levelMessages[Math.floor(Math.random() * levelMessages.length)]
}

// 绘制像素角色
const drawPlayer = (player) => {
  ctx.value.fillStyle = '#FF6B6B'
  ctx.value.fillRect(player.x, player.y, player.width, player.height)

  // 绘制眼睛
  ctx.value.fillStyle = '#FFF'
  ctx.value.fillRect(player.x + 8, player.y + 8, 6, 6)
  ctx.value.fillRect(player.x + 18, player.y + 8, 6, 6)

  // 绘制瞳孔
  ctx.value.fillStyle = '#000'
  ctx.value.fillRect(player.x + 10, player.y + 10, 2, 2)
  ctx.value.fillRect(player.x + 20, player.y + 10, 2, 2)
}

// 绘制道具
const drawItem = (item) => {
  if (item.type === 'credit') {
    ctx.value.fillStyle = '#FFD700'
  } else if (item.type === 'mealTicket') {
    ctx.value.fillStyle = '#4CAF50'
  } else if (item.type === 'blueCube') {
    ctx.value.fillStyle = '#2196F3'
  }
    ctx.value.fillStyle = '#4CAF50'
  }

  ctx.value.fillRect(item.x, item.y, item.width, item.height)

  // 绘制道具图标
  ctx.value.fillStyle = '#FFF'
  if (item.type === 'credit') {
    ctx.value.fillRect(item.x + 5, item.y + 5, 10, 3)
    ctx.value.fillRect(item.x + 5, item.y + 12, 10, 3)
  } else {
    ctx.value.fillRect(item.x + 3, item.y + 8, 14, 8)
  }
}

// 绘制障碍
const drawObstacle = (obstacle) => {
  ctx.value.fillStyle = '#666'
  ctx.value.fillRect(obstacle.x, obstacle.y, obstacle.width, obstacle.height)

  // 绘制障碍图标
  ctx.value.fillStyle = '#FF0000'
  ctx.value.fillRect(obstacle.x + 7, obstacle.y + 5, 11, 3)
  ctx.value.fillRect(obstacle.x + 7, obstacle.y + 12, 11, 3)
  ctx.value.fillRect(obstacle.x + 7, obstacle.y + 19, 11, 3)
}

// 绘制NPC
const drawNPC = (npc) => {
  ctx.value.fillStyle = '#2196F3'
  ctx.value.fillRect(npc.x, npc.y, npc.width, npc.height)

  // 绘制NPC眼睛
  ctx.value.fillStyle = '#FFF'
  ctx.value.fillRect(npc.x + 7, npc.y + 7, 5, 5)
  ctx.value.fillRect(npc.x + 18, npc.y + 7, 5, 5)

  // 绘制NPC嘴巴
  ctx.value.fillStyle = '#000'
  ctx.value.fillRect(npc.x + 10, npc.y + 18, 10, 2)
}

// 检测碰撞
const checkCollision = (rect1, rect2) => {
  return rect1.x < rect2.x + rect2.width &&
    rect1.x + rect1.width > rect2.x &&
    rect1.y < rect2.y + rect2.height &&
    rect1.y + rect1.height > rect2.y
}

// 键盘控制
const handleKeyDown = (e) => {
  keysRef.value[e.key] = true

  if (e.key === 'ArrowUp' || e.key === ' ') {
    e.preventDefault()
  }
}

const handleKeyUp = (e) => {
  keysRef.value[e.key] = false
}

// 触摸控制
const handleTouchStart = (e) => {
  e.preventDefault()
  touchStartXRef.value = e.touches[0].clientX
  touchStartYRef.value = e.touches[0].clientY
}

const handleTouchEnd = (e) => {
  e.preventDefault()
  const touchEndX = e.changedTouches[0].clientX
  const touchEndY = e.changedTouches[0].clientY

  const deltaX = touchEndX - touchStartXRef.value
  const deltaY = touchEndY - touchStartYRef.value

  // 处理左右移动
  if (Math.abs(deltaX) > Math.abs(deltaY)) {
    if (deltaX > 50) {
      keysRef.value['ArrowRight'] = true
      setTimeout(() => { keysRef.value['ArrowRight'] = false }, 100)
    } else if (deltaX < -50) {
      keysRef.value['ArrowLeft'] = true
      setTimeout(() => { keysRef.value['ArrowLeft'] = false }, 100)
    }
  } else {
    // 处理跳跃
    if (deltaY < -50) {
      keysRef.value['ArrowUp'] = true
      setTimeout(() => { keysRef.value['ArrowUp'] = false }, 100)
    }
  }
}

// 游戏循环
const gameLoop = () => {
  if (props.gameState !== 'playing') return

  const canvas = canvasRef.value
  const player = playerRef.value

  // 清空画布
  ctx.value.fillStyle = '#87CEEB'
  ctx.value.fillRect(0, 0, canvas.width, canvas.height)

  // 绘制场景背景
  drawLevelBackground(props.currentLevel)

  // 更新玩家状态
  updatePlayer(player)

  // 更新道具
  updateItems(itemsRef.value)

  // 更新障碍
  updateObstacles(obstaclesRef.value)

  // 更新NPC
  updateNPCs(npcsRef.value)

  // 更新粒子效果
  updateParticles(particlesRef.value)

  // 绘制所有元素
  drawPlayer(player)
  itemsRef.value.forEach(item => drawItem(item))
  obstaclesRef.value.forEach(obstacle => drawObstacle(obstacle))
  npcsRef.value.forEach(npc => drawNPC(npc))
  particlesRef.value.forEach(particle => drawParticle(particle))

  // 检测碰撞
  checkCollisions()

  // 检查通关条件
  checkWinCondition()

  gameLoopRef.value = requestAnimationFrame(gameLoop)
}

// 更新玩家
const updatePlayer = (player) => {
  const canvas = canvasRef.value

  // 左右移动
  if (keysRef.value['ArrowLeft'] || keysRef.value['a']) {
    player.x -= player.speed
    player.direction = -1
  }
  if (keysRef.value['ArrowRight'] || keysRef.value['d']) {
    player.x += player.speed
    player.direction = 1
  }

  // 跳跃
  if ((keysRef.value['ArrowUp'] || keysRef.value[' '] || keysRef.value['w']) && player.onGround) {
    player.jumpForce = -25
    player.onGround = false
  }

  // 应用重力
  player.jumpForce += player.gravity
  player.y += player.jumpForce

  // 地面碰撞
  if (player.y + player.height >= canvas.height - 50) {
    player.y = canvas.height - 50 - player.height
    player.jumpForce = 0
    player.onGround = true
  }

  // 边界检测
  if (player.x < 0) player.x = 0
  if (player.x + player.width > canvas.width) player.x = canvas.width - player.width

  // 更新动画帧
  player.frame++
  if (player.frame >= player.frameCount * player.frameSpeed) {
    player.frame = 0
  }
}

// 更新道具
const updateItems = (items) => {
  items.forEach(item => {
    item.frame++
    if (item.frame >= 8 * item.frameSpeed) {
      item.frame = 0
    }
  })
}

// 更新障碍
const updateObstacles = (obstacles) => {
  const canvas = canvasRef.value

  obstacles.forEach(obstacle => {
    obstacle.x += obstacle.moveSpeed * obstacle.moveDirection

    // 边界检测，反弹
    if (obstacle.x <= 0 || obstacle.x + obstacle.width >= canvas.width) {
      obstacle.moveDirection *= -1
    }
  })
}

// 更新NPC
const updateNPCs = (npcs) => {
  npcs.forEach(npc => {
    npc.frame++
    if (npc.frame >= 6 * npc.frameSpeed) {
      npc.frame = 0
    }
  })
}

// 更新粒子效果
const updateParticles = (particles) => {
  particles.forEach((particle, index) => {
    particle.x += particle.vx
    particle.y += particle.vy
    particle.life--
    particle.alpha = particle.life / particle.maxLife

    if (particle.life <= 0) {
      particles.splice(index, 1)
    }
  })
}

// 绘制粒子效果
const drawParticle = (particle) => {
  ctx.value.fillStyle = `rgba(${particle.color.r}, ${particle.color.g}, ${particle.color.b}, ${particle.alpha})`
  ctx.value.fillRect(particle.x, particle.y, particle.size, particle.size)
}

// 绘制场景背景
const drawLevelBackground = (level) => {
  const canvas = canvasRef.value

  if (level === 1) {
    // 教学楼背景
    ctx.value.fillStyle = '#90A4AE'
    ctx.value.fillRect(0, canvas.height - 100, canvas.width, 100)

    // 窗户
    for (let i = 0; i < canvas.width; i += 50) {
      ctx.value.fillStyle = '#2196F3'
      ctx.value.fillRect(i + 10, canvas.height - 180, 30, 50)
    }
  } else if (level === 2) {
    // 食堂背景
    ctx.value.fillStyle = '#8D6E63'
    ctx.value.fillRect(0, canvas.height - 100, canvas.width, 100)

    // 餐桌
    for (let i = 0; i < canvas.width; i += 80) {
      ctx.value.fillStyle = '#A1887F'
      ctx.value.fillRect(i + 10, canvas.height - 150, 60, 20)
    }
  } else if (level === 3) {
    // 图书馆背景
    ctx.value.fillStyle = '#78909C'
    ctx.value.fillRect(0, canvas.height - 100, canvas.width, 100)

    // 书架
    for (let i = 0; i < canvas.width; i += 60) {
      ctx.value.fillStyle = '#546E7A'
      ctx.value.fillRect(i + 5, canvas.height - 180, 50, 100)
    }
  }
}

// 检测所有碰撞
const checkCollisions = () => {
  const player = playerRef.value

  // 道具碰撞
  itemsRef.value.forEach((item, index) => {
    if (checkCollision(player, item)) {
      emit('update-score', item.value)
      itemsRef.value.splice(index, 1)

      // 添加收集粒子效果
      addCollectParticles(item.x + item.width / 2, item.y + item.height / 2, item.type)

      // 蓝色方块彩蛋提示
      if (item.type === 'blueCube') {
        showEasterEggMessage()
      }
    }
  })

  // 障碍碰撞
  obstaclesRef.value.forEach((obstacle, index) => {
    if (checkCollision(player, obstacle)) {
      emit('update-life', -obstacle.damage)
      obstaclesRef.value.splice(index, 1)

      // 添加碰撞粒子效果
      addHitParticles(player.x + player.width / 2, player.y + player.height / 2)
    }
  })

  // NPC碰撞
  npcsRef.value.forEach((npc, index) => {
    if (checkCollision(player, npc) && !npc.interacted) {
      npc.interacted = true

      // 显示NPC消息
      showNPCMessage(npc.message)

      // 添加互动粒子效果
      addInteractionParticles(npc.x + npc.width / 2, npc.y + npc.height / 2)
    }

// 显示彩蛋提示
const showEasterEggMessage = () => {
  const messages = [
    '发现神秘蓝色方块！',
    '隐藏的秘密被你发现了！',
    '蓝色方块蕴含着特殊力量！',
    '恭喜你找到彩蛋！',
    '这是一个不为人知的秘密...'
  ]
  const randomMessage = messages[Math.floor(Math.random() * messages.length)]

  const messageEl = document.createElement('div')
  messageEl.style.cssText = `
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: rgba(33, 150, 243, 0.9);
    color: white;
    padding: 25px;
    border-radius: 8px;
    font-family: 'Courier New', monospace;
    font-size: 1.3rem;
    text-align: center;
    z-index: 1001;
    max-width: 350px;
    border: 3px solid #fff;
    box-shadow: 0 0 20px rgba(33, 150, 243, 0.6);
  `
  messageEl.textContent = randomMessage
  document.body.appendChild(messageEl)

  setTimeout(() => {
    document.body.removeChild(messageEl)
  }, 4000)
}
  })
}

// 显示NPC消息
const showNPCMessage = (message) => {
  const messageEl = document.createElement('div')
  messageEl.style.cssText = `
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: rgba(0, 0, 0, 0.8);
    color: white;
    padding: 20px;
    border-radius: 8px;
    font-family: 'Courier New', monospace;
    font-size: 1.2rem;
    text-align: center;
    z-index: 1000;
    max-width: 300px;
  `
  messageEl.textContent = message
  document.body.appendChild(messageEl)

  setTimeout(() => {
    document.body.removeChild(messageEl)
  }, 3000)
}

// 添加收集粒子效果
const addCollectParticles = (x, y, type) => {
  let color
  if (type === 'credit') {
    color = { r: 255, g: 215, b: 0 }
  } else if (type === 'mealTicket') {
    color = { r: 76, g: 175, b: 80 }
  } else if (type === 'blueCube') {
    color = { r: 33, g: 150, b: 243 }
  }
  const particleCount = type === 'blueCube' ? 15 : 8
  for (let i = 0; i < particleCount; i++) {
    particlesRef.value.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 8,
      vy: (Math.random() - 0.5) * 8,
      size: type === 'blueCube' ? 6 : 4,
      color: color,
      life: type === 'blueCube' ? 40 : 30,
      maxLife: type === 'blueCube' ? 40 : 30,
      alpha: 1
    })
  }
}

// 添加碰撞粒子效果
const addHitParticles = (x, y) => {
  for (let i = 0; i < 12; i++) {
    particlesRef.value.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 10,
      vy: (Math.random() - 0.5) * 10,
      size: 5,
      color: { r: 255, g: 0, b: 0 },
      life: 20,
      maxLife: 20,
      alpha: 1
    })
  }
}

// 添加互动粒子效果
const addInteractionParticles = (x, y) => {
  for (let i = 0; i < 10; i++) {
    particlesRef.value.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 6,
      vy: (Math.random() - 0.5) * 6,
      size: 3,
      color: { r: 33, g: 150, b: 243 },
      life: 40,
      maxLife: 40,
      alpha: 1
    })
  }
}

// 检查通关条件
const checkWinCondition = () => {
  // 简单的通关条件：收集所有道具
  if (itemsRef.value.length === 0) {
    emit('level-clear')
  }
}

// 调整画布大小
const resizeCanvas = () => {
  const canvas = canvasRef.value
  const container = canvas.parentElement

  // 保持4:3的游戏比例
  const aspectRatio = 4 / 3
  let width = container.clientWidth
  let height = container.clientHeight

  if (width / height > aspectRatio) {
    width = height * aspectRatio
  } else {
    height = width / aspectRatio
  }

  canvas.width = width
  canvas.height = height

  // 重新初始化游戏对象
  if (playerRef.value) {
    initGame()
  }
}

// 初始化游戏
const initGame = () => {
  playerRef.value = createPlayer()
  itemsRef.value = createItems(props.currentLevel)
  obstaclesRef.value = createObstacles(props.currentLevel)
  npcsRef.value = createNPCs(props.currentLevel)
  particlesRef.value = []
}

// 监听游戏状态变化
watch(() => props.gameState, (newState) => {
  if (newState === 'playing') {
    gameLoop()
  }
})

// 监听关卡变化
watch(() => props.currentLevel, (newLevel) => {
  initGame()
})

onMounted(() => {
  ctx.value = canvasRef.value.getContext('2d')

  // 设置像素化渲染
  ctx.value.imageSmoothingEnabled = false

  // 调整画布大小
  resizeCanvas()

  // 初始化游戏
  initGame()

  // 绑定事件监听
  window.addEventListener('keydown', handleKeyDown)
  window.addEventListener('keyup', handleKeyUp)
  window.addEventListener('resize', resizeCanvas)
  canvasRef.value.addEventListener('touchstart', handleTouchStart)
  canvasRef.value.addEventListener('touchend', handleTouchEnd)
  canvasRef.value.addEventListener('touchmove', (e) => e.preventDefault())

  // 开始游戏循环
  if (props.gameState === 'playing') {
    gameLoop()
  }
})

onUnmounted(() => {
  // 清理事件监听
  window.removeEventListener('keydown', handleKeyDown)
  window.removeEventListener('keyup', handleKeyUp)
  window.removeEventListener('resize', resizeCanvas)

  // 停止游戏循环
  if (gameLoopRef.value) {
    cancelAnimationFrame(gameLoopRef.value)
  }
})
</script>

<template>
  <div class="game-canvas-container">
    <canvas ref="canvasRef" class="game-canvas"></canvas>
  </div>
</template>

<style scoped>
.game-canvas-container {
  width: 100%;
  height: calc(100vh - 100px);
  display: flex;
  justify-content: center;
  align-items: center;
  background: #87CEEB;
  overflow: hidden;
}

.game-canvas {
  image-rendering: pixelated;
  image-rendering: crisp-edges;
  border: 4px solid #333;
  border-radius: 8px;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
}

@media (max-width: 768px) {
  .game-canvas-container {
    height: calc(100vh - 80px);
  }

  .game-canvas {
    border-width: 2px;
  }
}
</style>
