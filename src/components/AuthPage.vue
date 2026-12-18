<template>
  <div class="auth-page">
    <button class="back-btn" @click="$emit('navigate', 'landing')" aria-label="Назад">‹</button>
    <div class="auth-card">
      <h1 class="auth-title">Авторизация</h1>
      <form class="auth-form" @submit.prevent="$emit('navigate', 'catalog')">
        <label class="field">
          <span class="field-label">Email</span>
          <div class="input-wrap">
            <span class="input-icon">✉</span>
            <input class="input" type="email" placeholder="example@mail.ru" />
          </div>
        </label>
        <label class="field">
          <span class="field-label">Пароль</span>
          <div class="input-wrap">
            <span class="input-icon">🔒</span>
            <input class="input" type="password" placeholder="••••••••" />
          </div>
        </label>
        <div class="auth-row">
          <a class="link" @click.prevent="() => {}">Забыли пароль?</a>
        </div>
        <button class="btn btn-primary btn-block" type="submit">Войти</button>
      </form>
      <div class="divider"><span>или войти через</span></div>
      <div class="socials">
        <button class="social-btn" aria-label="ВКонтакте">VK</button>
        <button class="social-btn" aria-label="Google">G</button>
        <button class="social-btn" aria-label="Apple"></button>
      </div>
      <p class="auth-footer">
        У вас нет аккаунта?
        <a class="link" @click.prevent="$emit('navigate', 'catalog')">Зарегистрироваться</a>
      </p>
    </div>
  </div>
</template>

<style scoped>
.auth-page {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background:
    radial-gradient(900px 500px at 50% -10%, rgba(124, 92, 255, 0.28), transparent 60%),
    var(--bg);
  padding: 24px;
}

.back-btn {
  position: absolute;
  top: 24px;
  left: 24px;
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--bg-card);
  color: var(--accent-light);
  font-size: 26px;
  line-height: 1;
}

.auth-card {
  width: 100%;
  max-width: 420px;
}

.auth-title {
  text-align: center;
  font-size: 30px;
  font-weight: 700;
  color: var(--accent-light);
  margin-bottom: 28px;
}

.field {
  display: block;
  margin-bottom: 16px;
}

.field-label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.input-wrap {
  position: relative;
}

.input-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  font-size: 15px;
}

.input {
  width: 100%;
  padding: 14px 14px 14px 44px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--text);
  font-size: 14px;
  outline: none;
  transition: border-color 0.15s ease;
}
.input:focus {
  border-color: var(--accent);
}

.auth-row {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 18px;
}

.link {
  color: var(--accent-light);
  cursor: pointer;
}

.divider {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 22px 0;
  color: var(--text-muted);
  font-size: 13px;
}
.divider::before,
.divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: var(--border);
}

.socials {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin-bottom: 26px;
}

.social-btn {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  background: var(--accent-soft);
  color: #fff;
  font-weight: 700;
  font-size: 15px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s ease;
}
.social-btn:hover {
  background: rgba(124, 92, 255, 0.28);
}

.auth-footer {
  text-align: center;
  color: var(--text-muted);
  font-size: 14px;
}

.btn-primary {
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 14px 38px rgba(124, 92, 255, 0.45);
}
.btn-block {
  width: 100%;
  padding: 14px;
  border-radius: var(--radius-sm);
  font-size: 15px;
  font-weight: 600;
}
</style>