<template>
  <div class="bg-white rounded-lg shadow-sm border border-gray-200 p-6">
    <h3 class="text-lg font-semibold text-gray-800 mb-4">Upcoming Assignments</h3>
    <div class="space-y-3">
      <AssignmentCard
        v-for="assignment in assignments"
        :key="assignment.title"
        :title="assignment.title"
        :dueDate="assignment.dueDate"
        :status="assignment.status"
      />
    </div>
  </div>
</template>

<script setup>
import AssignmentCard from './AssignmentCard.vue'

const assignments = [
  {
    title: 'Composition API Quiz',
    dueDate: 'June 15',
    status: 'completed'
  },
  {
    title: 'Props Lab Exercise',
    dueDate: 'June 15',
    status: 'pending'
  }
]
</script>