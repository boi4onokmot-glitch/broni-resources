<template>
  <div class="landing">
    <div class="hero">
      <h1 class="hero-title">Бронирование</h1>
      <p class="hero-subtitle">общих ресурсов</p>
      <button class="btn btn-primary hero-btn" @click="$emit('navigate', 'catalog')">
        Начать пользоваться
      </button>
    </div>
  </div>
</template>

<style scoped>
.landing {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background:
    radial-gradient(1200px 700px at 20% 10%, rgba(124, 92, 255, 0.32), transparent 60%),
    radial-gradient(900px 600px at 85% 90%, rgba(124, 92, 255, 0.18), transparent 55%),
    linear-gradient(160deg, #2b1f5e 0%, #17171b 55%, #101014 100%);
  text-align: center;
  padding: 24px;
}

.hero {
  max-width: 780px;
  width: 100%;
}

.hero-title {
  font-size: clamp(42px, 7vw, 84px);
  font-weight: 800;
  letter-spacing: -0.02em;
  background: linear-gradient(90deg, #fff 20%, #dcd0ff 90%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-subtitle {
  margin-top: 8px;
  font-size: clamp(18px, 2.5vw, 30px);
  font-weight: 500;
  color: #cfc4ff;
}

.hero-btn {
  margin-top: 48px;
  padding: 16px 44px;
  font-size: 17px;
  font-weight: 600;
  border-radius: 14px;
  box-shadow: 0 14px 40px rgba(124, 92, 255, 0.4);
}

.btn-primary {
  background: linear-gradient(135deg, #8b6bff, #6a4bff);
  color: #fff;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 18px 48px rgba(124, 92, 255, 0.55);
}
</style>