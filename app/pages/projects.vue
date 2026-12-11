<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="mb-12">
      <h1 class="text-3xl md:text-4xl font-bold text-white mb-4">Projects</h1>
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
      />
    </div>
  </div>
</template>

<script setup>
const projects = [
  {
    id: 'student-information-management',
    title: 'Student Information Management (WIP)',
    image: '/projects/student-info-management.png',
    repoUrl: 'https://github.com/Dottermemes/student-information-management',
    repoLabel: 'GitHub Repository'
  },
  {
    id: 'attendease-system',
    title: 'AttendEase (Coming soon)',
    image: '/projects/attendease.png',
    repoUrl: 'N/A',
    repoLabel: 'Coming Soon'
  }
  ,
  {
    id: 'fsuu-thesis-archive',
    title: 'Thesis Archive',
    image: '/projects/fsuu-thesis-archive.png',
    repoUrl: 'https://github.com/JovanRom20/student-archive-system-portal',
    repoLabel: 'GitHub Repository'
  }
  
]
</script>
