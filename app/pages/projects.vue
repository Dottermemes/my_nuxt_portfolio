<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="mb-12">
      <h1 class="text-3xl md:text-4xl font-bold text-white mb-4">My Projects</h1>
      <div class="h-1 w-20 bg-blue-500 rounded-full"></div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
      <ProjectCard
        v-for="project in projects"
        :key="project.id"
        :title="project.title"
        :image="project.image"
        :repo-url="project.repoUrl"
        :repo-label="project.repoLabel"
        @select="selectedProject = project"
      />
    </div>

    <ProjectModal
      :project="selectedProject"
      @close="selectedProject = null"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'

const selectedProject = ref(null)

const projects = [
  {
    id: 'student-information-management',
    title: 'Student Information Management (WIP)',
    image: '/projects/student-info-management.png',
    repoUrl: 'https://github.com/Dottermemes/student-information-management',
    repoLabel: 'GitHub Repository',
    description:
      'A web-based system built with PHP, Laravel, Tailwind, and SQLITE for organizing student records, enrollment details, and academic data with streamlined management workflows.'
  },
  {
    id: 'attendease-system',
    title: 'AttendEase',
    image: '/projects/attendease.png',
    repoUrl: 'https://github.com/Dottermemes/attendease-system',
    repoLabel: 'GitHub Repository',
    description:
      "An attendance tracking, and an early warning system with a student dashboard application that tracks the student's attendance and their course/subject status, and a teacher dashboard application currently in development."
  },
  {
    id: 'fsuu-thesis-archive',
    title: 'Thesis Archive',
    image: '/projects/fsuu-thesis-archive.png',
    repoUrl: 'https://github.com/JovanRom20/student-archive-system-portal',
    repoLabel: 'GitHub Repository',
    description:
      'A college department repository built with Java, JSP and PostgreSQL for archiving, authenticating, and searching student theses.'
  }
]
</script>
