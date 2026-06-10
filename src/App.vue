<template>
  <div class="page">
    <div class="header">
      <div class="title">{{ ui.title }}</div>
      <div class="lang-toggle">
        <button class="lang-btn" :class="{ active: lang === 'ru' }" @click="lang = 'ru'">RU</button>
        <button class="lang-btn" :class="{ active: lang === 'en' }" @click="lang = 'en'">EN</button>
      </div>
    </div>

    <div class="scoreboard">
      <div class="score-item">
        <div class="score-num">{{ scorePlayer }}</div>
        <div class="score-label">{{ ui.you }}</div>
      </div>
      <div class="score-divider">:</div>
      <div class="score-item">
        <div class="score-num">{{ scoreAI }}</div>
        <div class="score-label">AI</div>
      </div>
    </div>

    <div class="arena-wrap" ref="arenaRef">
      <canvas ref="canvas" class="arena"></canvas>
      <div class="overlay" v-if="state === 'idle'" @click="startGame">
        <div class="overlay-title">{{ ui.clickToStart }}</div>
        <div class="overlay-sub">{{ ui.controls }}</div>
      </div>
      <div class="overlay" v-if="state === 'paused'" @click="togglePause">
        <div class="overlay-title">{{ ui.paused }}</div>
        <div class="overlay-sub">{{ ui.clickToContinue }}</div>
      </div>
      <div class="overlay" v-if="state === 'goal'">
        <div class="overlay-title" :class="lastScorer === 'player' ? 'win' : 'lose'">
          {{ lastScorer === 'player' ? ui.goal : ui.missed }}
        </div>
      </div>
    </div>

    <div class="controls-row">
      <button class="btn" @click="startGame" v-if="state === 'idle'">{{ ui.start }}</button>
      <button class="btn" @click="togglePause" v-if="state === 'playing'">{{ ui.pause }}</button>
      <button class="btn" @click="togglePause" v-if="state === 'paused'">{{ ui.resume }}</button>
      <button class="btn" @click="resetGame">{{ ui.reset }}</button>
      <div class="difficulty">
        <button v-for="d in currentDifficulties" :key="d.key" class="diff-btn" :class="{ active: difficulty === d.key }" @click="setDifficulty(d.key)" :disabled="state === 'playing'">{{ d.label }}</button>
      </div>
    </div>

    <div class="hint">{{ ui.hint }}</div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const lang = ref('ru')

const UI = {
  ru: {
    title: 'Пинг-понг',
    you: 'ты',
    clickToStart: 'Нажми чтобы начать',
    controls: 'W/S или ↑/↓ для управления',
    paused: 'Пауза',
    clickToContinue: 'Нажми чтобы продолжить',
    goal: 'Гол! 🎉',
    missed: 'Пропустил 😬',
    start: 'Начать',
    pause: 'Пауза',
    resume: 'Продолжить',
    reset: 'Сброс',
    hint: 'Управление: W/S или стрелки ↑↓ · Пробел — пауза',
    difficulties: [
      { key: 'easy',   label: 'Легко' },
      { key: 'normal', label: 'Норм' },
      { key: 'hard',   label: 'Сложно' },
    ],
  },
  en: {
    title: 'Ping-pong',
    you: 'you',
    clickToStart: 'Click to start',
    controls: 'W/S or ↑/↓ to control',
    paused: 'Paused',
    clickToContinue: 'Click to continue',
    goal: 'Goal! 🎉',
    missed: 'Missed 😬',
    start: 'Start',
    pause: 'Pause',
    resume: 'Resume',
    reset: 'Reset',
    hint: 'Controls: W/S or arrow keys ↑↓ · Space — pause',
    difficulties: [
      { key: 'easy',   label: 'Easy' },
      { key: 'normal', label: 'Normal' },
      { key: 'hard',   label: 'Hard' },
    ],
  },
}

const ui = computed(() => UI[lang.value])
const currentDifficulties = computed(() => UI[lang.value].difficulties)

const canvas = ref(null)
const arenaRef = ref(null)
const state = ref('idle')
const scorePlayer = ref(0)
const scoreAI = ref(0)
const lastScorer = ref(null)
const difficulty = ref('normal')

const AI_SPEED = { easy: 2.5, normal: 4, hard: 6 }

let ctx, animId
const W = 700, H = 400
const PAD_W = 12, PAD_H = 80, BALL_R = 8
let ball, playerPad, aiPad, keys

function initGame() {
  ball = { x: W / 2, y: H / 2, vx: (Math.random() > 0.5 ? 1 : -1) * 5, vy: (Math.random() * 4 - 2) }
  playerPad = { x: 20, y: H / 2 - PAD_H / 2 }
  aiPad = { x: W - 20 - PAD_W, y: H / 2 - PAD_H / 2 }
  keys = {}
}

function setDifficulty(key) { difficulty.value = key }

function startGame() { initGame(); state.value = 'playing'; loop() }

function resetGame() {
  cancelAnimationFrame(animId)
  scorePlayer.value = 0; scoreAI.value = 0
  state.value = 'idle'; initGame(); drawStatic()
}

function togglePause() {
  if (state.value === 'playing') { state.value = 'paused'; cancelAnimationFrame(animId) }
  else if (state.value === 'paused') { state.value = 'playing'; loop() }
}

function loop() {
  if (state.value !== 'playing') return
  update(); draw()
  animId = requestAnimationFrame(loop)
}

function update() {
  if (keys['w'] || keys['arrowup'])   playerPad.y -= 6
  if (keys['s'] || keys['arrowdown']) playerPad.y += 6
  playerPad.y = Math.max(0, Math.min(H - PAD_H, playerPad.y))

  const aiCenter = aiPad.y + PAD_H / 2
  const aiSpd = AI_SPEED[difficulty.value]
  if (aiCenter < ball.y - 5) aiPad.y += aiSpd
  if (aiCenter > ball.y + 5) aiPad.y -= aiSpd
  aiPad.y = Math.max(0, Math.min(H - PAD_H, aiPad.y))

  ball.x += ball.vx; ball.y += ball.vy

  if (ball.y - BALL_R < 0)  { ball.y = BALL_R;     ball.vy *= -1 }
  if (ball.y + BALL_R > H)  { ball.y = H - BALL_R; ball.vy *= -1 }

  if (ball.x - BALL_R < playerPad.x + PAD_W && ball.x - BALL_R > playerPad.x && ball.y > playerPad.y && ball.y < playerPad.y + PAD_H) {
    ball.vx = Math.abs(ball.vx) * 1.05
    ball.vy += (ball.y - (playerPad.y + PAD_H / 2)) * 0.1
    ball.x = playerPad.x + PAD_W + BALL_R
  }
  if (ball.x + BALL_R > aiPad.x && ball.x + BALL_R < aiPad.x + PAD_W && ball.y > aiPad.y && ball.y < aiPad.y + PAD_H) {
    ball.vx = -Math.abs(ball.vx) * 1.05
    ball.vy += (ball.y - (aiPad.y + PAD_H / 2)) * 0.1
    ball.x = aiPad.x - BALL_R
  }

  const maxSpd = 14
  ball.vx = Math.max(-maxSpd, Math.min(maxSpd, ball.vx))
  ball.vy = Math.max(-maxSpd, Math.min(maxSpd, ball.vy))

  if (ball.x < 0) { scoreAI.value++; lastScorer.value = 'ai'; goal() }
  if (ball.x > W) { scorePlayer.value++; lastScorer.value = 'player'; goal() }
}

function goal() {
  cancelAnimationFrame(animId); state.value = 'goal'
  setTimeout(() => { initGame(); state.value = 'playing'; loop() }, 1200)
}

function draw() {
  ctx.clearRect(0, 0, W, H)
  ctx.fillStyle = '#0d0d14'; ctx.fillRect(0, 0, W, H)
  ctx.setLineDash([8, 8]); ctx.strokeStyle = 'rgba(255,255,255,0.08)'; ctx.lineWidth = 2
  ctx.beginPath(); ctx.moveTo(W / 2, 0); ctx.lineTo(W / 2, H); ctx.stroke()
  ctx.setLineDash([])
  ctx.fillStyle = '#f0ede8'
  roundRect(ctx, playerPad.x, playerPad.y, PAD_W, PAD_H, 4)
  roundRect(ctx, aiPad.x, aiPad.y, PAD_W, PAD_H, 4)
  ctx.beginPath(); ctx.arc(ball.x, ball.y, BALL_R, 0, Math.PI * 2); ctx.fillStyle = '#f0d040'; ctx.fill()
  ctx.beginPath(); ctx.arc(ball.x, ball.y, BALL_R + 4, 0, Math.PI * 2); ctx.fillStyle = 'rgba(240,208,64,0.15)'; ctx.fill()
}

function drawStatic() {
  if (!ctx) return
  ctx.clearRect(0, 0, W, H); ctx.fillStyle = '#0d0d14'; ctx.fillRect(0, 0, W, H)
  ctx.setLineDash([8, 8]); ctx.strokeStyle = 'rgba(255,255,255,0.08)'; ctx.lineWidth = 2
  ctx.beginPath(); ctx.moveTo(W / 2, 0); ctx.lineTo(W / 2, H); ctx.stroke(); ctx.setLineDash([])
  ctx.fillStyle = '#f0ede8'
  roundRect(ctx, 20, H / 2 - PAD_H / 2, PAD_W, PAD_H, 4)
  roundRect(ctx, W - 20 - PAD_W, H / 2 - PAD_H / 2, PAD_W, PAD_H, 4)
  ctx.beginPath(); ctx.arc(W / 2, H / 2, BALL_R, 0, Math.PI * 2); ctx.fillStyle = '#f0d040'; ctx.fill()
}

function roundRect(ctx, x, y, w, h, r) {
  ctx.beginPath()
  ctx.moveTo(x + r, y); ctx.lineTo(x + w - r, y); ctx.quadraticCurveTo(x + w, y, x + w, y + r)
  ctx.lineTo(x + w, y + h - r); ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h)
  ctx.lineTo(x + r, y + h); ctx.quadraticCurveTo(x, y + h, x, y + h - r)
  ctx.lineTo(x, y + r); ctx.quadraticCurveTo(x, y, x + r, y)
  ctx.closePath(); ctx.fill()
}

function onKey(e, down) {
  keys[e.key.toLowerCase()] = down
  if (e.key === ' ') { e.preventDefault(); if (down) togglePause() }
  if (['arrowup','arrowdown'].includes(e.key.toLowerCase())) e.preventDefault()
}

function resize() {
  if (!canvas.value || !arenaRef.value) return
  const maxW = Math.min(arenaRef.value.clientWidth, 700)
  const scale = maxW / 700
  canvas.value.width = 700; canvas.value.height = 400
  canvas.value.style.width = maxW + 'px'
  canvas.value.style.height = (400 * scale) + 'px'
}

onMounted(() => {
  ctx = canvas.value.getContext('2d')
  resize(); initGame(); drawStatic()
  window.addEventListener('keydown', e => onKey(e, true))
  window.addEventListener('keyup',   e => onKey(e, false))
  window.addEventListener('resize', resize)
})

onUnmounted(() => {
  cancelAnimationFrame(animId)
  window.removeEventListener('keydown', e => onKey(e, true))
  window.removeEventListener('keyup',   e => onKey(e, false))
  window.removeEventListener('resize', resize)
})
</script>

<style>
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'DM Sans', sans-serif; background: #0a0a0f; color: #f0ede8; min-height: 100vh; display: flex; justify-content: center; padding: 40px 16px 60px; }
.page { width: 100%; max-width: 720px; display: flex; flex-direction: column; align-items: center; gap: 20px; }
.header { display: flex; align-items: center; justify-content: center; gap: 20px; }
.title { font-family: 'DM Serif Display', serif; font-size: 42px; line-height: 1; }
.lang-toggle { display: flex; gap: 4px; background: #16161e; border: 1px solid rgba(255,255,255,0.08); border-radius: 100px; padding: 3px; }
.lang-btn { padding: 5px 16px; border-radius: 100px; border: none; background: transparent; color: rgba(240,237,232,0.4); font-family: 'DM Sans', sans-serif; font-size: 13px; font-weight: 500; cursor: pointer; transition: all 0.15s; }
.lang-btn:hover { color: #f0ede8; }
.lang-btn.active { background: rgba(255,255,255,0.1); color: #f0ede8; }
.scoreboard { display: flex; align-items: center; gap: 20px; }
.score-item { text-align: center; }
.score-num { font-family: 'DM Serif Display', serif; font-size: 48px; line-height: 1; }
.score-label { font-size: 11px; color: rgba(240,237,232,0.3); text-transform: uppercase; letter-spacing: 0.1em; }
.score-divider { font-family: 'DM Serif Display', serif; font-size: 36px; color: rgba(240,237,232,0.2); }
.arena-wrap { position: relative; width: 100%; }
.arena { display: block; border-radius: 12px; border: 1px solid rgba(255,255,255,0.07); }
.overlay { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px; background: rgba(10,10,15,0.75); border-radius: 12px; cursor: pointer; backdrop-filter: blur(2px); }
.overlay-title { font-family: 'DM Serif Display', serif; font-size: 32px; color: #f0ede8; }
.overlay-title.win { color: #4caf72; }
.overlay-title.lose { color: #e8433a; }
.overlay-sub { font-size: 13px; color: rgba(240,237,232,0.35); }
.controls-row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; justify-content: center; }
.btn { padding: 9px 22px; border-radius: 100px; border: 1px solid rgba(255,255,255,0.15); background: rgba(255,255,255,0.05); color: #f0ede8; font-family: 'DM Sans', sans-serif; font-size: 13px; cursor: pointer; transition: all 0.15s; }
.btn:hover { background: rgba(255,255,255,0.1); }
.difficulty { display: flex; gap: 6px; }
.diff-btn { padding: 8px 16px; border-radius: 100px; border: 1px solid rgba(255,255,255,0.1); background: transparent; color: rgba(240,237,232,0.4); font-family: 'DM Sans', sans-serif; font-size: 13px; cursor: pointer; transition: all 0.15s; }
.diff-btn:hover:not(:disabled) { border-color: rgba(255,255,255,0.25); color: #f0ede8; }
.diff-btn.active { border-color: #f0ede8; color: #f0ede8; background: rgba(255,255,255,0.06); }
.diff-btn:disabled { opacity: 0.4; cursor: default; }
.hint { font-size: 11px; color: rgba(240,237,232,0.2); letter-spacing: 0.04em; }
</style>