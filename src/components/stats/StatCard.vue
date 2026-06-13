<template>
  <div class="bg-white rounded-lg shadow-sm border border-gray-200 p-5 hover:shadow-md transition-shadow">
    <div class="flex items-center gap-3 mb-3">
      <span class="text-2xl">{{ icon }}</span>
      <h4 class="text-sm font-medium text-gray-600">{{ title }}</h4>
    </div>
    <p class="text-2xl font-bold text-gray-800">
      {{ value }}{{ total ? ` / ${total}` : '%' }}
    </p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  value: Number,
  icon: String,
  total: Number
})
</script>