<script setup lang="ts">
import { doctors } from '../data/hospital'
import { RouterLink } from 'vue-router'
import DoctorAvatar from '../components/DoctorAvatar.vue'
</script>

<template>
  <main class="page">
    <h1>专家团队</h1>
    <p class="lead">备注：所有人物资料均由 AI 生成，为虚拟演示信息。点击姓名查看完整履历。</p>
    <div class="grid">
      <article v-for="(doc, index) in doctors" :key="doc.name" class="card">
        <DoctorAvatar :name="doc.name" :variant="index" />
        <div>
          <h2><RouterLink :to="{ name: 'doctor-detail', params: { id: doc.id } }">{{ doc.name }} →</RouterLink></h2>
          <p class="meta">{{ doc.dept }} · {{ doc.title }}</p>
          <p>{{ doc.intro }}</p>
        </div>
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
  gap: 1rem;
}

.card {
  display: flex;
  gap: 1rem;
  background: #fff;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  padding: 1.25rem;
  box-shadow: var(--shadow);
}

h2 {
  font-size: 1.2rem;
  font-weight: 700;
}

.meta {
  color: var(--color-primary);
  font-weight: 600;
  margin-bottom: 0.35rem;
}
</style>
