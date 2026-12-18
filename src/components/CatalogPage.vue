<template>
  <div class="catalog">
    <header class="header">
      <div class="header-inner">
        <button class="logo" @click="$emit('navigate', 'landing')">Бронирование</button>
        <div class="search-bar">
          <span class="search-icon">🔍</span>
          <input class="search-input" placeholder="Поиск ресурсов..." />
        </div>
        <nav class="nav">
          <button class="nav-icon" aria-label="Избранное" @click="$emit('navigate', 'favorites')">
            ♥
          </button>
          <button class="nav-icon" aria-label="Аккаунт" @click="$emit('navigate', 'account')">
            <span class="avatar avatar-sm">И</span>
          </button>
        </nav>
      </div>
    </header>

    <main class="catalog-main">
      <div class="catalog-head">
        <h2 class="catalog-title">Рекомендации</h2>
        <button class="chip active">Все категории</button>
      </div>

      <section class="cards-grid">
        <article class="card" v-for="item in recommended" :key="item.id">
          <div class="card-cover" :class="'cover-' + (item.id % 4)"></div>
          <div class="card-body">
            <button class="fav" :class="{ active: item.fav }" @click="item.fav = !item.fav">♥</button>
            <h3 class="card-title">{{ item.name }}</h3>
            <p class="card-meta">{{ item.category }}</p>
            <p class="card-address">{{ item.address }}</p>
            <div class="card-foot">
              <span class="price">{{ item.price }}</span>
              <button class="btn btn-sm" @click="openBooking(item)">Забронировать</button>
            </div>
          </div>
        </article>
      </section>

      <section class="section">
        <h2 class="catalog-title">Популярное</h2>
        <div class="cards-grid compact">
          <article class="card" v-for="item in popular" :key="item.id">
            <div class="card-cover" :class="'cover-' + ((item.id + 2) % 4)"></div>
            <div class="card-body">
              <button class="fav" :class="{ active: item.fav }" @click="item.fav = !item.fav">♥</button>
              <h3 class="card-title">{{ item.name }}</h3>
              <p class="card-meta">{{ item.category }}</p>
              <p class="card-address">{{ item.address }}</p>
              <div class="card-foot">
                <span class="price">{{ item.price }}</span>
                <button class="btn btn-sm" @click="openBooking(item)">Забронировать</button>
              </div>
            </div>
          </article>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['navigate'])

const recommended = reactive([
  { id: 1, name: 'Фотограф на мероприятие', category: 'Услуги', address: 'Тверь, улица Байконурская, 69', price: 'от 2 500 ₽ / час', fav: true },
  { id: 2, name: 'Конференц-зал «Гермес»', category: 'Помещения', address: 'Тверь, улица Байконурская, 69', price: 'от 1 200 ₽ / час', fav: false },
  { id: 3, name: 'Маникюр в студии «NailStudio»', category: 'Услуги', address: 'Тверь, улица Дзержинского, 1', price: 'от 1 800 ₽', fav: true },
  { id: 4, name: 'Автомойка «BestWash»', category: 'Авто', address: 'Тверь, проспект Победы, 12', price: 'от 600 ₽', fav: false }
])

const popular = reactive([
  { id: 5, name: 'Ресторан «ВэМу»', category: 'Фуд-пространства', address: 'Тверь, набережная Степана Разина, 9', price: 'от 3 000 ₽', fav: false },
  { id: 6, name: 'Фотостудия «Вспышка»', category: 'Помещения', address: 'Тверь, улица Трёхсвятская, 21', price: 'от 900 ₽ / час', fav: true },
  { id: 7, name: 'Каток «СпортАрена»', category: 'Спорт', address: 'Тверь, улица Коминтерна, 14', price: 'от 350 ₽ / час', fav: false }
])

function openBooking(item) {
  emit('booking', item)
  emit('navigate', 'booking')
}
</script>

<style scoped>
.catalog {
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
  max-width: 520px;
  position: relative;
}

.search-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  font-size: 14px;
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
.search-input::placeholder {
  color: var(--text-muted);
}

.nav {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-left: auto;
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

.catalog-main {
  max-width: 1180px;
  margin: 0 auto;
  padding: 32px 20px 64px;
}

.catalog-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 24px;
}

.catalog-title {
  font-size: 24px;
  font-weight: 700;
}

.chip {
  padding: 9px 18px;
  border-radius: 999px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  color: var(--text-muted);
  font-size: 13px;
  font-weight: 600;
}
.chip.active {
  background: var(--accent-soft);
  border-color: var(--accent);
  color: var(--accent-light);
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 20px;
  margin-bottom: 40px;
}
.cards-grid.compact {
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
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
  color: #fff;
  font-size: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.fav.active {
  color: #ff5a7e;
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

.section {
  margin-top: 8px;
}
</style>