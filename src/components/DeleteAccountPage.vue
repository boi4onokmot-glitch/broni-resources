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
      <h2 class="sheet-title danger-title">Удалить аккаунт</h2>
      <p class="text">Вы уверены, что хотите удалить аккаунт? Это действие нельзя отменить. Все ваши бронирования и данные будут удалены.</p>
      <div class="icon-block">🕑</div>
      <button class="btn btn-danger" @click="remove">Удалить мой аккаунт</button>
      <button class="btn btn-ghost" @click="$emit('navigate', 'settings')">Отменить</button>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(['navigate'])

function remove() {
  if (confirm('Точно удалить аккаунт?')) {
    emit('navigate', 'landing')
  }
}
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
  text-align: center;
}

.sheet-title {
  font-size: 18px;
  font-weight: 700;
  margin-bottom: 12px;
}
.danger-title {
  color: var(--danger);
}

.text {
  color: var(--text-muted);
  font-size: 14px;
  margin-bottom: 18px;
}

.icon-block {
  width: 96px;
  height: 96px;
  margin: 0 auto 18px;
  border-radius: 24px;
  background: var(--accent-soft);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 42px;
}

.btn {
  width: 100%;
  padding: 13px;
  border-radius: var(--radius-sm);
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 10px;
}
.btn-danger {
  background: linear-gradient(135deg, #ff5a6e, #d8364c);
  color: #fff;
}
.btn-ghost {
  background: var(--bg-card-2);
  color: var(--text-muted);
  margin-bottom: 0;
}
</style>