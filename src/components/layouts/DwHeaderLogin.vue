<template>
  <div class="dw-header-login">
    <div class="dw-header-content">
      <div class="dw-header-left">

        <span class="dw-header-title">问卷调查管理系统</span>
      </div>

      <div class="dw-header-right">
        <!-- Reserved for future actions -->
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DwHeaderLogin'
}
</script>

<style scoped>
.dw-header-login {
  width: 100%;
  height: 60px;
  background: transparent;
}

.dw-header-content {
  max-width: 1200px;
  height: 100%;
  margin: 0 auto;
  padding: 0 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.dw-header-left {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  gap: 12px;
}

.dw-header-icon {
  height: 32px;
  width: auto;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.3));
}

.dw-header-title {
  color: white;
  font-size: 28px;
  font-weight: 600;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3),
               0 1px 2px rgba(0, 0, 0, 0.5);
  letter-spacing: 1px;
}

.dw-header-center {
  flex: 1;
  display: flex;
  justify-content: center;
  padding: 0 20px;
}

.dw-header-slogan {
  color: white;
  font-size: 16px;
  font-weight: 500;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3),
               0 1px 2px rgba(0, 0, 0, 0.5);
  letter-spacing: 0.5px;
}

.dw-header-right {
  flex-shrink: 0;
  min-width: 100px;
}

/* Responsive design */
@media (max-width: 768px) {
  .dw-header-content {
    padding: 0 20px;
  }

  .dw-header-slogan {
    font-size: 14px;
  }
}

@media (max-width: 576px) {
  .dw-header-center {
    display: none;
  }
}
</style>
