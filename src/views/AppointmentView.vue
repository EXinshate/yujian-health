<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRoute } from 'vue-router'
import { departments } from '../data/hospital'

const route = useRoute()
const submitted = ref(false)
const form = reactive({
  name: '',
  phone: '',
  dept: typeof route.query.dept === 'string' ? route.query.dept : '',
  date: '',
  note: '',
})

function onSubmit() {
  submitted.value = true
}
</script>

<template>
  <main class="page">
    <h1>预约挂号</h1>
    <p class="lead">填写信息后将生成演示预约单，不会提交到真实医院系统。</p>

    <form v-if="!submitted" class="form" @submit.prevent="onSubmit">
      <label>
        姓名
        <input v-model="form.name" required placeholder="请输入就诊人姓名" />
      </label>
      <label>
        手机号
        <input v-model="form.phone" required pattern="^1\d{10}$" placeholder="11 位手机号" />
      </label>
      <label>
        预约科室
        <select v-model="form.dept" required>
          <option disabled value="">请选择科室</option>
          <option v-for="item in departments" :key="item.id" :value="item.name">
            {{ item.name }}
          </option>
        </select>
      </label>
      <label>
        期望日期
        <input v-model="form.date" required type="date" />
      </label>
      <label class="full">
        病情简述（选填）
        <textarea v-model="form.note" rows="4" placeholder="症状、过敏史等" />
      </label>
      <button type="submit">提交预约</button>
    </form>

    <section v-else class="success">
      <h2>预约已记录（演示）</h2>
      <p>{{ form.name }}，您已预约「{{ form.dept }}」，日期 {{ form.date }}。</p>
      <p>工作人员将通过 {{ form.phone }} 与您联系确认号源。</p>
      <button type="button" @click="submitted = false">再约一次</button>
    </section>
  </main>
</template>

<style scoped>
.page {
  padding: 3rem 6vw 4rem;
  max-width: 760px;
}

h1,
h2 {
  color: var(--color-heading);
  font-weight: 700;
}

.lead {
  color: var(--color-muted);
  margin: 0.5rem 0 1.5rem;
}

.form {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  background: #fff;
  padding: 1.5rem;
  border-radius: var(--radius);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow);
}

label {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  font-weight: 600;
}

.full,
button {
  grid-column: 1 / -1;
}

input,
select,
textarea {
  border: 1px solid var(--color-border);
  border-radius: 10px;
  padding: 0.65rem 0.75rem;
  background: #f8fffe;
}

button {
  background: var(--color-primary);
  color: #fff;
  border: 0;
  border-radius: 999px;
  padding: 0.75rem 1rem;
  font-weight: 700;
  cursor: pointer;
}

.success {
  background: #fff;
  padding: 1.5rem;
  border-radius: var(--radius);
  border: 1px solid var(--color-border);
}

.success p {
  margin: 0.5rem 0 1rem;
}

@media (max-width: 700px) {
  .form {
    grid-template-columns: 1fr;
  }
}
</style>
