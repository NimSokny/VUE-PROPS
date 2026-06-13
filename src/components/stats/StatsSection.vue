<template>
  <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6">
    <StatCard
      v-for="stat in stats"
      :key="stat.title"
      :title="stat.title"
      :value="stat.value"
      :icon="stat.icon"
      :total="stat.total"
    />
  </div>
</template>

<script setup>
import StatCard from './StatCard.vue'

const stats = [
  {
    title: 'Lessons Completed',
    value: 12,
    total: 20,
    icon: '📘'
  },
  {
    title: 'Exercises Done',
    value: 8,
    total: 10,
    icon: '📝'
  },
  {
    title: 'Current Score',
    value: 92,
    total: null,
    icon: '🎯'
  },
  {
    title: 'Attendance Rate',
    value: 95,
    total: null,
    icon: '📅'
  }
]
</script>