<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink, useRoute } from 'vue-router'
import DoctorAvatar from '../components/DoctorAvatar.vue'
import { doctors } from '../data/hospital'
import { doctorProfiles } from '../data/doctorProfiles'

const route = useRoute()
const doctorIndex = computed(() => doctors.findIndex((item) => item.id === route.params.id))
const doctor = computed(() => doctors[doctorIndex.value])
const profile = computed(() => doctor.value ? doctorProfiles[doctor.value.id] : undefined)
</script>

<template>
  <main class="page">
    <RouterLink class="back" to="/doctors">← 返回专家团队</RouterLink>
    <template v-if="doctor">
      <p class="notice">备注：本页全部资料由 AI 生成，人物、机构、学历、经历、研究项目与排班均为虚构，仅用于项目展示。</p>
      <header class="profile">
        <DoctorAvatar class="portrait" :name="doctor.name" :variant="doctorIndex" />
        <div>
          <h1>{{ doctor.name }}</h1>
          <p class="meta">{{ doctor.dept }} · {{ doctor.title }}（虚拟）</p>
          <p>{{ doctor.intro }}</p>
        </div>
      </header>
      <div class="details">
        <section>
          <h2>个人简介</h2>
          <p>{{ profile?.overview ?? doctor.biography }}</p>
          <dl>
            <dt>从业年限</dt><dd>{{ doctor.experience }}</dd>
            <dt>教育背景</dt><dd>{{ doctor.education }}</dd>
            <template v-if="profile">
              <dt>团队职责</dt><dd>{{ profile.role }}</dd>
              <dt>语言能力</dt><dd>{{ profile.languages }}</dd>
            </template>
          </dl>
        </section>
        <section>
          <h2>专业方向（虚拟）</h2>
          <ul class="tags"><li v-for="item in doctor.specialties" :key="item">{{ item }}</li></ul>
          <h2>模拟出诊时间</h2>
          <p>{{ doctor.schedule }}</p>
          <p v-if="profile">{{ profile.location }}</p>
          <p class="muted">排班仅作展示，不提供真实号源。</p>
        </section>
        <template v-if="profile">
          <section class="wide">
            <h2>服务理念</h2>
            <blockquote>{{ profile.philosophy }}</blockquote>
          </section>
          <section>
            <h2>教育与进修经历</h2>
            <ol class="timeline">
              <li v-for="item in profile.training" :key="item.period">
                <strong>{{ item.period }}</strong><p>{{ item.description }}</p>
              </li>
            </ol>
          </section>
          <section>
            <h2>工作履历</h2>
            <ol class="timeline">
              <li v-for="item in profile.career" :key="item.period">
                <strong>{{ item.period }}</strong><p>{{ item.description }}</p>
              </li>
            </ol>
          </section>
          <section class="wide">
            <h2>专业方向与服务内容</h2>
            <div class="services">
              <article v-for="item in profile.services" :key="item.title">
                <h3>{{ item.title }}</h3><p>{{ item.description }}</p>
              </article>
            </div>
          </section>
          <section>
            <h2>研究兴趣与项目</h2>
            <ul class="list"><li v-for="item in profile.research" :key="item">{{ item }}</li></ul>
          </section>
          <section>
            <h2>教学与团队建设</h2>
            <ul class="list"><li v-for="item in profile.teaching" :key="item">{{ item }}</li></ul>
          </section>
          <section>
            <h2>门诊服务流程</h2>
            <ol class="list"><li v-for="item in profile.visit" :key="item">{{ item }}</li></ol>
          </section>
          <section>
            <h2>个人兴趣</h2><p>{{ profile.interests }}</p>
            <p class="muted">资料来源：AI 生成的虚拟人物设定。</p>
          </section>
        </template>
      </div>
    </template>
    <section v-else class="empty">
      <h1>未找到该医生资料</h1>
      <p>请返回专家团队，选择已有的虚拟医生查看。</p>
    </section>
  </main>
</template>

<style scoped>
.page { width: 100%; max-width: 1100px; margin: 0 auto; padding: 2rem 6vw 4rem; }
.back { display: inline-block; margin-bottom: 1.25rem; }
.notice { padding: 1rem; background: #e2f5ef; border: 1px solid var(--color-border); border-radius: 12px; margin-bottom: 1.5rem; }
.profile { display: flex; align-items: center; gap: 1.5rem; margin-bottom: 2rem; }
.portrait { width: 112px; height: 112px; }
h1 { color: var(--color-heading); font-size: 2rem; }
.meta { color: var(--color-primary); margin: 0.3rem 0 0.75rem; }
.details { display: grid; grid-template-columns: 1fr 1fr; gap: 1.25rem; }
section { padding: 1.5rem; background: #fff; border: 1px solid var(--color-border); border-radius: var(--radius); }
h2 { font-size: 1.15rem; margin-bottom: 0.75rem; }
dl { margin-top: 1rem; }
dt { font-weight: 600; margin-top: 0.75rem; }
dd { margin: 0; color: var(--color-muted); }
.tags { display: flex; flex-wrap: wrap; gap: 0.5rem; list-style: none; padding: 0; margin-bottom: 1.5rem; }
.tags li { padding: 0.35rem 0.75rem; border-radius: 999px; background: var(--color-bg); color: var(--color-primary); }
.muted { margin-top: 0.5rem; color: var(--color-muted); font-size: 0.9rem; }
.wide { grid-column: 1 / -1; }
.timeline { list-style: none; margin: 0; padding-left: 1rem; border-left: 2px solid var(--color-border); }
.timeline li + li { margin-top: 1.25rem; }
.timeline strong { color: var(--color-primary); }
.timeline p { margin-top: 0.4rem; }
.list { padding-left: 1.25rem; }
.list li + li { margin-top: 0.85rem; }
.services { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem; }
.services article { background: var(--color-bg); padding: 1rem; border-radius: 12px; }
h3 { font-size: 1rem; margin-bottom: 0.5rem; color: var(--color-primary); }
blockquote { margin: 0; border-left: 3px solid var(--color-primary); padding-left: 1rem; line-height: 1.9; }
@media (max-width: 700px) { .details { grid-template-columns: 1fr; } .profile { align-items: flex-start; flex-direction: column; } }
</style>
