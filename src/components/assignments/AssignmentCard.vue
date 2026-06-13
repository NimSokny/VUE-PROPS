<template>
  <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg border border-gray-200">
    <div class="flex-1">
      <h4 class="font-medium text-gray-800">{{ title }}</h4>
      <p v-if="status === 'completed'" class="text-sm text-green-600 flex items-center gap-1 mt-1">
        <span class="text-green-500">✓</span> COMPLETED
      </p>
      <p v-else class="text-sm text-orange-600 flex items-center gap-1 mt-1">
        <span class="text-orange-500">⏳</span> PENDING - {{ dueDate }}
      </p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  dueDate: String,
  status: String
})
</script>