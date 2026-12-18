<template>
  <div class="favorites">
    <header class="header">
      <div class="header-inner">
        <button class="logo" @click="$emit('navigate', 'landing')">Бронирование</button>
        <div class="search-bar">
          <span class="search-icon">🔍</span>
          <input class="search-input" placeholder="Поиск" />
        </div>
        <button class="nav-icon" @click="$emit('navigate', 'account')">
          <span class="avatar avatar-sm">И</span>
        </button>
      </div>
    </header>

    <main class="favorites-main">
      <div class="favorites-top">
        <button class="back" @click="$emit('navigate', 'account')" aria-label="Назад">‹</button>
        <button class="chip active">≡ Все категории</button>
      </div>
      <h1 class="title">Избранное</h1>

      <div class="cards-grid">
        <article class="card" v-for="item in items" :key="item.id">
          <div class="card-cover" :class="'cover-' + (item.id % 4)"></div>
          <div class="card-body">
            <button class="fav active" @click="remove(item.id)">♥</button>
            <h3 class="card-title">{{ item.name }}</h3>
            <p class="card-meta">{{ item.category }}</p>
            <p class="card-address">{{ item.address }}</p>
            <div class="card-foot">
              <span class="price">{{ item.price }}</span>
              <button class="btn btn-sm" @click="$emit('navigate', 'booking')">Забронировать</button>
            </div>
          </div>
        </article>
      </div>
      <p v-if="!items.length" class="empty">В избранном пока пусто</p>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineEmits(['navigate'])

const items = ref([
  { id: 1, name: 'Фотограф на мероприятие', category: 'Услуги', address: 'Тверь, улица Байконурская, 69', price: 'от 2 500 ₽ / час' },
  { id: 2, name: 'Конференц-зал «Гермес»', category: 'Помещения', address: 'Тверь, улица Байконурская, 69', price: 'от 1 200 ₽ / час' },
  { id: 3, name: 'Автомойка «BestWash»', category: 'Авто', address: 'Тверь, проспект Победы, 12', price: 'от 600 ₽' }
])

function remove(id) {
  items.value = items.value.filter((item) => item.id !== id)
}
</script>

<style scoped>
.favorites {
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
  gap: 24px;
}

.logo {
  font-size: 20px;
  font-weight: 800;
  color: var(--accent-light);
  white-space: nowrap;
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

.nav-icon {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--bg-card);
  display: flex;
  align-items: center;
  justify-content: center;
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
.avatar-sm {
  width: 26px;
  height: 26px;
  font-size: 12px;
}

.favorites-main {
  max-width: 1180px;
  margin: 0 auto;
  padding: 24px 20px 64px;
}

.favorites-top {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 18px;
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

.chip {
  padding: 9px 18px;
  border-radius: 999px;
  background: var(--accent-soft);
  border: 1px solid var(--accent);
  color: var(--accent-light);
  font-size: 13px;
  font-weight: 600;
}

.title {
  font-size: 26px;
  font-weight: 700;
  margin-bottom: 22px;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
}

.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow);
}

.card-cover {
  height: 150px;
  background-size: cover;
  background-position: center;
}
.cover-0 {
  background: linear-gradient(135deg, #6a4bff, #2b1f5e 70%);
}
.cover-1 {
  background: linear-gradient(135deg, #4b6bff, #1f2f5e 70%);
}
.cover-2 {
  background: linear-gradient(135deg, #8b5bff, #3a1f5e 70%);
}
.cover-3 {
  background: linear-gradient(135deg, #5ec8ff, #1f4d5e 70%);
}

.card-body {
  padding: 14px 16px 16px;
  position: relative;
}

.fav {
  position: absolute;
  top: 14px;
  right: 14px;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: rgba(23, 23, 27, 0.6);
  color: #ff5a7e;
  font-size: 15px;
}

.card-title {
  font-size: 16px;
  font-weight: 650;
  margin-bottom: 4px;
  padding-right: 30px;
}

.card-meta {
  font-size: 12px;
  color: var(--accent-light);
  font-weight: 600;
  margin-bottom: 4px;
}

.card-address {
  font-size: 13px;
  color: var(--text-muted);
  margin-bottom: 12px;
}

.card-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.price {
  font-size: 15px;
  font-weight: 700;
  white-space: nowrap;
}

.btn {
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
  border-radius: 10px;
  font-weight: 600;
}
.btn-sm {
  padding: 9px 14px;
  font-size: 13px;
}

.empty {
  text-align: center;
  color: var(--text-muted);
  padding: 60px 0;
}
</style>