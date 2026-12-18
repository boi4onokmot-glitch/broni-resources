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
      <h2 class="sheet-title">Изменить пароль</h2>
      <form class="form" @submit.prevent="save">
        <label class="field">
          <span class="field-label">Старый пароль</span>
          <input class="input" type="password" v-model="oldPass" placeholder="••••••••" required />
        </label>
        <label class="field">
          <span class="field-label">Новый пароль</span>
          <input class="input" type="password" v-model="newPass" placeholder="••••••••" required />
        </label>
        <label class="field">
          <span class="field-label">Новый пароль еще раз</span>
          <input class="input" type="password" v-model="repeatPass" placeholder="••••••••" required />
        </label>
        <button class="btn btn-primary" type="submit">Сохранить изменения</button>
        <button class="btn btn-ghost" type="button" @click="$emit('navigate', 'settings')">Отменить</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineEmits(['navigate'])

const oldPass = ref('')
const newPass = ref('')
const repeatPass = ref('')

function save() {
  if (newPass.value !== repeatPass.value) {
    alert('Пароли не совпадают')
    return
  }
  alert('Пароль изменён')
  oldPass.value = ''
  newPass.value = ''
  repeatPass.value = ''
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
  max-height: 92vh;
  overflow-y: auto;
}

.sheet-title {
  text-align: center;
  font-size: 18px;
  font-weight: 700;
  margin-bottom: 20px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.field-label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.input {
  width: 100%;
  padding: 13px 14px;
  background: var(--bg-card-2);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--text);
  outline: none;
}
.input:focus {
  border-color: var(--accent);
}

.btn {
  width: 100%;
  padding: 13px;
  border-radius: var(--radius-sm);
  font-size: 15px;
  font-weight: 600;
}
.btn-primary {
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
}
.btn-ghost {
  background: var(--bg-card-2);
  color: var(--danger);
}
</style>