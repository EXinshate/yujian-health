<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import { hospitalName } from './data/hospital'
</script>

<template>
  <div class="layout">
    <header class="topbar">
      <RouterLink class="brand" to="/">
        <span class="mark" aria-hidden="true">十</span>
        <span>
          <strong>{{ hospitalName }}</strong>
          <small>综合门诊 · 健康管理</small>
        </span>
      </RouterLink>
      <nav>
        <RouterLink to="/">首页</RouterLink>
        <RouterLink to="/departments">科室</RouterLink>
        <RouterLink to="/doctors">专家</RouterLink>
        <RouterLink to="/about">关于</RouterLink>
        <RouterLink class="cta" to="/appointment">预约挂号</RouterLink>
      </nav>
    </header>

    <RouterView />

    <footer class="footer">
      <p>和睦医疗 · 虚拟医疗服务展示</p>
      <p class="note">备注：本站资料由 AI 生成，机构、人物、资历、地址及排班均为虚构演示信息，不提供真实诊疗或预约服务。</p>
    </footer>
  </div>
</template>

<style scoped>
.layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  padding: 1rem 6vw;
  background: #fff;
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 10;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--color-heading);
}

.brand strong {
  display: block;
  font-size: 1.15rem;
}

.brand small {
  display: block;
  color: var(--color-muted);
  font-size: 0.8rem;
}

.mark {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--color-primary);
  color: #fff;
  display: grid;
  place-items: center;
  font-weight: 700;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem 1rem;
  align-items: center;
}

nav a {
  color: var(--color-muted);
  padding: 0.35rem 0;
}

nav a.router-link-active {
  color: var(--color-primary);
  font-weight: 600;
}

.cta {
  background: var(--color-primary);
  color: #fff !important;
  padding: 0.45rem 0.9rem !important;
  border-radius: 999px;
  font-weight: 600;
}

.footer {
  margin-top: auto;
  padding: 1.5rem 6vw 2rem;
  color: var(--color-muted);
  font-size: 0.9rem;
  border-top: 1px solid var(--color-border);
  background: #fff;
}

.note {
  opacity: 0.8;
}

@media (max-width: 800px) {
  .topbar {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
