<script setup lang="ts">
withDefaults(defineProps<{ name: string; variant?: number }>(), { variant: 0 })
const backgrounds = ['#d5f5ed', '#e5edff', '#ffecd5', '#f5e3ef']
</script>

<template>
  <svg class="doctor-avatar" viewBox="0 0 120 120" role="img" :aria-label="`${name}的虚拟头像`">
    <circle cx="60" cy="60" r="60" :fill="backgrounds[variant % 4]" />
    <path v-if="variant % 2" d="M32 74V45C32 10 88 10 88 45V78Z" fill="#354b50" />
    <path d="M16 120V104C16 82 39 80 60 80S104 82 104 104V120" fill="#fff" />
    <path d="M47 82L60 112 73 82" fill="#25988e" />
    <path d="M51 68V84Q60 94 69 84V68" fill="#e9ae8e" />
    <ellipse cx="60" cy="49" rx="25" ry="30" fill="#f4c3a5" />
    <path v-if="variant % 2" d="M34 48C29 10 88 8 86 48Q70 40 66 29Q55 46 34 48" fill="#354b50" />
    <path v-else d="M35 46C27 17 53 13 68 19Q92 16 85 47L77 33Q54 42 43 34L40 48Z" :fill="variant === 2 ? '#59636b' : '#354b50'" />
    <g fill="#354b50">
      <circle cx="50" cy="51" r="2" /><circle cx="70" cy="51" r="2" />
    </g>
    <path d="M54 65Q60 70 66 65" fill="none" stroke="#b96758" stroke-width="2" stroke-linecap="round" />
    <g v-if="variant === 0" fill="none" stroke="#45636a" stroke-width="2">
      <rect x="41" y="44" width="16" height="14" rx="5" />
      <rect x="63" y="44" width="16" height="14" rx="5" />
      <path d="M57 49H63" />
    </g>
    <path d="M44 85V97Q44 108 35 108Q27 108 27 98V91M78 85V101" fill="none" stroke="#45636a" stroke-width="3" stroke-linecap="round" />
    <circle cx="78" cy="104" r="5" fill="#25988e" stroke="#45636a" stroke-width="2" />
  </svg>
</template>

<style scoped>
.doctor-avatar {
  display: block;
  width: 80px;
  height: 80px;
  flex-shrink: 0;
  border-radius: 50%;
  border: 3px solid #fff;
  box-shadow: 0 3px 12px #0f766e14;
}
</style>
