<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { departments } from '../data/hospital'
</script>

<template>
  <main class="page">
    <h1>科室介绍</h1>
    <p class="lead">按需选择科室，也可直接预约对应专家门诊。</p>
    <div class="grid">
      <article v-for="item in departments" :key="item.id" class="card">
        <h2>{{ item.name }}</h2>
        <p>{{ item.desc }}</p>
        <p class="hours">{{ item.hours }}</p>
        <RouterLink class="link" :to="{ path: '/appointment', query: { dept: item.name } }">
          预约该科室
        </RouterLink>
      </article>
    </div>
  </main>
</template>

<style scoped>
.page {
  padding: 3rem 6vw 4rem;
}

h1 {
  color: var(--color-heading);
  font-size: 2rem;
  font-weight: 700;
}

.lead {
  color: var(--color-muted);
  margin: 0.5rem 0 1.5rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1rem;
}

.card {
  background: #fff;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  padding: 1.25rem;
  box-shadow: var(--shadow);
}

h2 {
  font-size: 1.2rem;
  font-weight: 700;
  margin-bottom: 0.4rem;
}

.hours {
  color: var(--color-muted);
  font-size: 0.9rem;
  margin: 0.75rem 0;
}

.link {
  font-weight: 600;
}
</style>
