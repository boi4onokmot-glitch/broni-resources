<template>
  <div class="account">
    <div class="profile-header">
      <button class="back back-light" @click="$emit('navigate', 'catalog')" aria-label="Назад">‹</button>
      <div class="avatar avatar-lg">И</div>
      <h1 class="name">Иван Иванович</h1>
      <p class="email">ivan@example.ru</p>
    </div>

    <nav class="menu">
      <button class="menu-item" @click="$emit('navigate', 'favorites')">
        <span class="menu-text">Избранное</span>
        <span class="menu-icon">♥</span>
      </button>
      <button class="menu-item" @click="$emit('navigate', 'booking')">
        <span class="menu-text">Мой календарь</span>
        <span class="menu-icon">📅</span>
      </button>
      <button class="menu-item" @click="$emit('navigate', 'settings')">
        <span class="menu-text">Настройки</span>
        <span class="menu-icon">⚙</span>
      </button>
    </nav>
  </div>
</template>

<style scoped>
.account {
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
  top: 20px;
  left: 20px;
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--accent-soft);
  color: var(--accent-light);
  font-size: 26px;
  line-height: 1;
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

.email {
  margin-top: 4px;
  font-size: 14px;
  color: var(--text-muted);
}

.menu {
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.menu-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 18px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 14px;
  transition: border-color 0.15s ease;
}
.menu-item:hover {
  border-color: var(--accent);
}

.menu-text {
  font-size: 15px;
  font-weight: 600;
}

.menu-icon {
  color: var(--accent-light);
  font-size: 17px;
}
</style>