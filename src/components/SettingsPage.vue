<template>
  <div class="settings">
    <div class="profile-header">
      <button class="back back-light" @click="$emit('navigate', 'account')" aria-label="Назад">‹</button>
      <div class="avatar avatar-lg">И</div>
      <h1 class="name">Иван Иванович</h1>
    </div>

    <nav class="menu">
      <button class="menu-item" @click="$emit('navigate', 'notifications')">
        <span class="menu-text">Уведомления</span>
        <span class="chevron">›</span>
      </button>
      <button class="menu-item" @click="$emit('navigate', 'editProfile')">
        <span class="menu-text">Редактировать профиль</span>
        <span class="chevron">›</span>
      </button>
      <button class="menu-item" @click="$emit('navigate', 'changePassword')">
        <span class="menu-text">Изменить пароль</span>
        <span class="chevron">›</span>
      </button>
      <button class="menu-item danger" @click="$emit('navigate', 'deleteAccount')">
        <span class="menu-text">Выйти из аккаунта</span>
        <span class="chevron chevron-danger">›</span>
      </button>
    </nav>
  </div>
</template>

<style scoped>
.settings {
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

.chevron {
  color: var(--text-muted);
  font-size: 20px;
}

.danger {
  border-color: transparent;
}
.danger .menu-text {
  color: var(--danger);
}
.chevron-danger {
  color: var(--danger);
}
</style>