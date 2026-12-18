<template>
  <div class="booking">
    <header class="header">
      <div class="header-inner">
        <button class="back" @click="$emit('navigate', 'catalog')" aria-label="Назад">‹</button>
        <div class="search-bar">
          <span class="search-icon">🔍</span>
          <input class="search-input" placeholder="Поиск ресурсов..." />
        </div>
        <button class="nav-icon" aria-label="Избранное" @click="$emit('navigate', 'favorites')">♥</button>
        <button class="nav-icon avatar-nav" @click="$emit('navigate', 'account')">И</button>
      </div>
    </header>

    <main class="booking-main">
      <div class="calendar-panel">
        <div class="calendar">
          <div class="month-nav">
            <button class="month-btn">‹</button>
            <h2 class="month-title">МАЙ 2025</h2>
            <button class="month-btn">›</button>
          </div>
          <div class="weekdays">
            <span v-for="d in weekdays" :key="d">{{ d }}</span>
          </div>
          <div class="days">
            <span v-for="(d, i) in days" :key="i" class="day" :class="dayClass(d)">{{ d }}</span>
          </div>
        </div>

        <div class="slots">
          <h2 class="resource-title">{{ resource }}</h2>
          <p class="slots-date">Время на {{ selectedDateFormatted }}:</p>
          <div class="slot" v-for="slot in slots" :key="slot.time">
            <span class="slot-time">{{ slot.time }}</span>
            <button
              v-if="slot.state === 'free'"
              class="slot-btn"
              @click="bookedTime = slot.time"
            >
              Забронировать
            </button>
            <span v-else class="slot-busy">Время занято</span>
          </div>
        </div>
      </div>
    </main>

    <div v-if="bookedTime" class="toast">
      Вы забронировали время {{ bookedTime }} на 21 мая
      <button class="toast-close" @click="bookedTime = ''">✕</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineEmits(['navigate'])

const resource = 'Маникюр в студии «BeMy»'
const weekdays = ['ПН', 'ВТ', 'СР', 'ЧТ', 'ПТ', 'СБ', 'ВС']
const days = [
  28, 29, 30, 1, 2, 3, 4,
  5, 6, 7, 8, 9, 10, 11,
  12, 13, 14, 15, 16, 17, 18,
  19, 20, 21, 22, 23, 24, 25,
  26, 27, 28, 29, 30, 31, 1
]
const slots = [
  { time: '12:00', state: 'free' },
  { time: '14:00', state: 'busy' },
  { time: '16:00', state: 'free' },
  { time: '18:00', state: 'free' },
  { time: '20:00', state: 'free' }
]

const selectedDate = 21
const bookedTime = ref('')

const selectedDateFormatted = `${selectedDate} мая`

function dayClass(d) {
  if (d === selectedDate) return 'selected'
  if (d > 21) return 'available'
  return ''
}
</script>

<style scoped>
.booking {
  min-height: 100vh;
  background: var(--bg);
}

.header {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba(23, 23, 27, 0.9);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}

.header-inner {
  max-width: 1180px;
  margin: 0 auto;
  padding: 14px 20px;
  display: flex;
  align-items: center;
  gap: 16px;
}

.back {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--accent-soft);
  color: var(--accent-light);
  font-size: 26px;
  line-height: 1;
}

.search-bar {
  flex: 1;
  max-width: 480px;
  position: relative;
}
.search-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
}
.search-input {
  width: 100%;
  padding: 11px 14px 11px 40px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 12px;
  color: var(--text);
  outline: none;
}
.search-input:focus {
  border-color: var(--accent);
}

.nav-icon {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--bg-card);
  color: var(--accent-light);
  font-size: 17px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.avatar-nav {
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
  font-weight: 700;
}

.booking-main {
  max-width: 1180px;
  margin: 0 auto;
  padding: 36px 20px 64px;
}

.calendar-panel {
  display: grid;
  grid-template-columns: minmax(320px, 380px) 1fr;
  gap: 36px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 24px;
  padding: 30px;
}

.calendar {
  background: var(--bg-card-2);
  border-radius: 18px;
  padding: 22px;
}

.month-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18px;
}

.month-title {
  font-size: 18px;
  font-weight: 800;
  color: var(--accent-light);
  letter-spacing: 0.04em;
}

.month-btn {
  width: 34px;
  height: 34px;
  border-radius: 10px;
  background: var(--accent-soft);
  color: var(--accent-light);
  font-size: 18px;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 8px;
}
.weekdays span {
  text-align: center;
  font-size: 11px;
  font-weight: 700;
  color: var(--text-muted);
}

.days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.day {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 36px;
  border-radius: 10px;
  font-size: 13px;
  color: var(--text);
}
.day.selected {
  border: 2px solid var(--accent);
  background: #1e1a30;
  font-weight: 700;
}
.day.available {
  background: rgba(124, 92, 255, 0.22);
  color: var(--accent-light);
  font-weight: 700;
}

.slots {
  padding: 6px 0;
}

.resource-title {
  font-size: 22px;
  font-weight: 800;
  color: var(--accent-light);
  margin-bottom: 6px;
}

.slots-date {
  font-size: 16px;
  color: var(--text);
  margin-bottom: 22px;
}

.slot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  background: var(--bg-card-2);
  border-radius: 14px;
  padding: 14px 18px;
  margin-bottom: 12px;
}

.slot-time {
  font-size: 16px;
  font-weight: 700;
}

.slot-btn {
  padding: 9px 18px;
  border-radius: 10px;
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
  font-size: 13px;
  font-weight: 600;
}

.slot-busy {
  padding: 9px 18px;
  border-radius: 10px;
  background: var(--danger-soft);
  color: var(--danger);
  font-size: 13px;
  font-weight: 600;
}

.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bg-light);
  border: 1px solid var(--accent);
  color: var(--text);
  padding: 14px 20px;
  border-radius: 14px;
  box-shadow: var(--shadow);
  display: flex;
  align-items: center;
  gap: 14px;
  z-index: 50;
}

.toast-close {
  color: var(--text-muted);
  font-size: 15px;
}

@media (max-width: 860px) {
  .calendar-panel {
    grid-template-columns: 1fr;
    padding: 20px;
  }
}
</style>