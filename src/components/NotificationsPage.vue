<template>
  <div class="page">
    <div class="profile-header">
      <button class="back back-light" @click="$emit('navigate', 'settings')" aria-label="Назад">‹</button>
      <div class="avatar avatar-lg">И</div>
      <h1 class="name">Иван Иванович</h1>
    </div>

    <div class="overlay" @click="$emit('navigate', 'settings')"></div>
    <div class="sheet">
      <button class="back" @click="$emit('navigate', 'settings')" aria-label="Назад">‹</button>
      <h2 class="sheet-title">Уведомления</h2>
      <div class="toggles">
        <label class="toggle-row">
          <span>Электронная почта</span>
          <input v-model="emailOn" type="checkbox" class="switch" />
        </label>
        <label class="toggle-row">
          <span>Пуш-уведомления</span>
          <input v-model="pushOn" type="checkbox" class="switch" checked />
        </label>
        <label class="toggle-row">
          <span>СМС</span>
          <input v-model="smsOn" type="checkbox" class="switch" checked />
        </label>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineEmits(['navigate'])

const emailOn = ref(false)
const pushOn = ref(true)
const smsOn = ref(true)
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: var(--bg);
  max-width: 560px;
  margin: 0 auto;
}

.profile-header {
  position: relative;
  padding: 28px 24px 36px;
  background:
    radial-gradient(600px 300px at 30% 0%, rgba(124, 92, 255, 0.45), transparent 65%),
    linear-gradient(180deg, #2b1f5e 0%, #17171b 100%);
  text-align: center;
}

.back {
  position: absolute;
  top: 16px;
  left: 16px;
  width: 40px;
  height: 40px;
  border-radius: 12px;
  background: var(--accent-soft);
  color: #fff;
  font-size: 24px;
  line-height: 1;
  z-index: 5;
}
.back-light {
  background: rgba(255, 255, 255, 0.12);
  color: #fff;
}

.avatar {
  border-radius: 50%;
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
}
.avatar-lg {
  width: 88px;
  height: 88px;
  font-size: 34px;
  margin: 24px auto 14px;
  border: 3px solid rgba(255, 255, 255, 0.25);
}

.name {
  font-size: 22px;
  font-weight: 700;
}

.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.55);
  z-index: 30;
}

.sheet {
  position: fixed;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%);
  width: 100%;
  max-width: 560px;
  background: var(--bg-card);
  border-radius: 24px 24px 0 0;
  padding: 24px;
  z-index: 31;
  box-shadow: var(--shadow);
}

.sheet-title {
  text-align: center;
  font-size: 18px;
  font-weight: 700;
  margin-bottom: 20px;
}

.toggles {
  display: flex;
  flex-direction: column;
}

.toggle-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 4px;
  border-bottom: 1px solid var(--border);
  font-size: 15px;
  font-weight: 600;
}

.toggle-row:last-child {
  border-bottom: none;
}

.switch {
  appearance: none;
  width: 46px;
  height: 26px;
  border-radius: 999px;
  background: #3a3a43;
  position: relative;
  cursor: pointer;
  transition: background 0.15s ease;
  flex-shrink: 0;
}
.switch::after {
  content: '';
  position: absolute;
  top: 3px;
  left: 3px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #fff;
  transition: left 0.15s ease;
}
.switch:checked {
  background: var(--accent);
}
.switch:checked::after {
  left: 23px;
}
</style>