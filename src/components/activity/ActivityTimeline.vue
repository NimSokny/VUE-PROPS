<template>
  <div class="bg-white rounded-lg shadow-sm border border-gray-200 p-6">
    <h3 class="text-lg font-semibold text-gray-800 mb-4">Recent Activities</h3>
    <div class="space-y-3">
      <ActivityItem
        v-for="activity in activities"
        :key="activity.activityName"
        :activityName="activity.activityName"
        :date="activity.date"
        :type="activity.type"
      />
    </div>
  </div>
</template>

<script setup>
import ActivityItem from './ActivityItem.vue'

const activities = [
  {
    activityName: 'Submitted Exercise',
    date: '2 mins ago',
    type: 'submit'
  },
  {
    activityName: 'Quiz Completed',
    date: '1 hour ago',
    type: 'quiz'
  }
]
</script>