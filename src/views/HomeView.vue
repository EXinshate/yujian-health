<script setup lang="ts">
import { RouterLink } from 'vue-router'
import DoctorAvatar from '../components/DoctorAvatar.vue'
import { departments, doctors, hospitalName } from '../data/hospital'
</script>

<template>
  <main>
    <section class="hero">
      <div>
        <p class="eyebrow">以人为本 · 全程照护</p>
        <h1>在{{ hospitalName }}，把健康交给可信任的团队</h1>
        <p class="lead">
          提供内科、儿科、妇产科、外科及体检服务。支持线上预约、专家门诊与慢病随访。
        </p>
        <div class="actions">
          <RouterLink class="btn primary" to="/appointment">立即预约</RouterLink>
          <RouterLink class="btn ghost" to="/departments">查看科室</RouterLink>
        </div>
      </div>
      <ul class="stats">
        <li><strong>6</strong><span>重点科室</span></li>
        <li><strong>20+</strong><span>执业医师</span></li>
        <li><strong>7×12</strong><span>小时门诊</span></li>
      </ul>
    </section>

    <section class="section">
      <div class="section-head">
        <h2>重点科室</h2>
        <RouterLink to="/departments">全部科室 →</RouterLink>
      </div>
      <div class="grid">
        <article v-for="item in departments.slice(0, 4)" :key="item.id" class="card">
          <h3>{{ item.name }}</h3>
          <p>{{ item.desc }}</p>
          <small>{{ item.hours }}</small>
        </article>
      </div>
    </section>

    <section class="section">
      <div class="section-head">
        <h2>专家团队</h2>
        <RouterLink to="/doctors">查看全部 →</RouterLink>
      </div>
      <div class="grid doctors">
        <article v-for="(doc, index) in doctors.slice(0, 3)" :key="doc.name" class="card">
          <DoctorAvatar class="portrait" :name="doc.name" :variant="index" />
          <p class="dept">{{ doc.dept }} · {{ doc.title }}</p>
          <h3><RouterLink :to="{ name: 'doctor-detail', params: { id: doc.id } }">{{ doc.name }} →</RouterLink></h3>
          <p>{{ doc.intro }}</p>
        </article>
      </div>
    </section>
  </main>
</template>

<style scoped>
.hero,
.section {
  padding: 3rem 6vw;
}

.hero {
  display: grid;
  gap: 2rem;
  background:
    radial-gradient(circle at top right, #99f6e4 0%, transparent 40%),
    linear-gradient(180deg, #ecfeff, var(--color-bg));
}

h1 {
  max-width: 16ch;
  font-size: clamp(2rem, 4vw, 3.2rem);
  line-height: 1.2;
  color: var(--color-heading);
  font-weight: 700;
}

.eyebrow {
  color: var(--color-primary);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.lead {
  max-width: 42ch;
  color: var(--color-muted);
  margin: 1rem 0 1.5rem;
}

.actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  padding: 0.7rem 1.2rem;
  border-radius: 999px;
  font-weight: 600;
}

.primary {
  background: var(--color-primary);
  color: #fff;
}

.ghost {
  background: #fff;
  color: var(--color-primary);
  border: 1px solid var(--color-border);
}

.stats {
  display: flex;
  gap: 1rem;
  list-style: none;
  padding: 0;
}

.stats li {
  background: #fff;
  border-radius: var(--radius);
  padding: 1rem 1.25rem;
  box-shadow: var(--shadow);
  min-width: 120px;
}

.stats strong {
  display: block;
  font-size: 1.6rem;
  color: var(--color-primary);
  font-weight: 700;
}

.section-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 1.25rem;
}

h2 {
  font-size: 1.5rem;
  color: var(--color-heading);
  font-weight: 700;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  padding: 1.25rem;
  box-shadow: var(--shadow);
}

.card h3 {
  color: var(--color-heading);
  margin-bottom: 0.4rem;
  font-weight: 700;
}

.dept {
  color: var(--color-primary);
  font-size: 0.85rem;
  font-weight: 600;
}

.portrait {
  margin-bottom: 1rem;
}
</style>
