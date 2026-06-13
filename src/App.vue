<template>
  <div class="min-h-screen bg-gray-100">
    <Header />

    <div class="max-w-7xl mx-auto px-4 py-8">
      <CourseInfo
        courseName="Frontend Frameworks (Vue 3)"
        instructor="Prof. Evans"
        :progress="60"
      />

      <StatsSection />

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <StudentProfile
          avatar="https://placehold.co/150"
          fullName="Alex Morgan"
          email="alex.m@edu.com"
          batch="2026-A"
          track="Frontend"
        />

        <AssignmentList />

        <ActivityTimeline />
      </div>
    </div>

    <Footer />
  </div>
</template>

<script setup>
import Header from './components/layout/Header.vue'
import Footer from './components/layout/Footer.vue'
import CourseInfo from './components/course/CourseInfo.vue'
import StatsSection from './components/stats/StatsSection.vue'
import AssignmentList from './components/assignments/AssignmentList.vue'
import ActivityTimeline from './components/activity/ActivityTimeline.vue'
import StudentProfile from './components/student.vue/StudentProfile.vue'
</script>