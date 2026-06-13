<template>
  <div class="bg-white rounded-lg shadow-sm border border-gray-200 p-6">
    <div class="flex flex-col items-center text-center">
      <img 
        :src="avatar" 
        alt="Profile Avatar"
        class="w-24 h-24 rounded-full object-cover mb-4 border-2 border-gray-200"
      >
      <h3 class="text-xl font-semibold text-gray-800 mb-1">{{ fullName }}</h3>
      <p class="text-gray-600 text-sm mb-4">{{ email }}</p>
      <div class="w-full border-t border-gray-200 pt-4 space-y-2">
        <div class="flex justify-between">
          <span class="text-gray-600 text-sm">Batch:</span>
          <span class="font-medium text-gray-800 text-sm">{{ batch }}</span>
        </div>
        <div class="flex justify-between">
          <span class="text-gray-600 text-sm">Track:</span>
          <span class="font-medium text-gray-800 text-sm">{{ track }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  avatar: String,
  fullName: String,
  email: String,
  batch: String,
  track: String
})
</script>