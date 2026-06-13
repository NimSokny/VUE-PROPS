<template>
  <div class="flex items-center gap-3 p-3 bg-gray-50 rounded-lg border border-gray-200">
    <div 
      class="w-3 h-3 rounded-full"
      :class="type === 'submit' ? 'bg-green-500' : 'bg-yellow-500'"
    ></div>
    <div class="flex-1">
      <p class="font-medium text-gray-800">{{ activityName }}</p>
      <p class="text-sm text-gray-600">{{ date }}</p>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  activityName: { type: String, default: "Submitted Exercise" },
  date: { type: String, default: "2 mins ago" },
  type: { type: String, default: "submit" } 
})
</script>