<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="mb-12">
      <h1 class="text-3xl md:text-4xl font-bold text-white mb-4">My Portfolio</h1>
      <div class="h-1 w-20 bg-blue-500 rounded-full"></div>
    </div>
    
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-10">
      <!-- Left Column -->
      <div class="space-y-8 lg:col-span-1">
        <div class="bg-slate-800/50 border border-slate-700/50 rounded-2xl p-6">
          <h2 class="text-xl font-semibold text-white mb-6 flex items-center gap-2">
            Personal Details
          </h2>
          <ul class="space-y-4">
            <li class="flex items-start gap-3">
              <span class="text-slate-400 min-w-24">Name:</span>
              <span class="text-slate-200 font-medium">Jovan Krizstian N. Romano</span>
            </li>
            <li class="flex items-start gap-3">
              <span class="text-slate-400 min-w-24">Location:</span>
              <span class="text-slate-200">Butuan City, Caraga, PH</span>
            </li>
            <li class="flex items-start gap-3">
              <span class="text-slate-400 min-w-24">Role:</span>
              <span class="text-slate-200">Full-Stack Developer</span>
            </li>
          </ul>
        </div>
        
        <div class="bg-slate-800/50 border border-slate-700/50 rounded-2xl p-6">
          <h2 class="text-xl font-semibold text-white mb-6 flex items-center gap-2">
            Education
          </h2>
          <div class="relative pl-4 border-l border-slate-700">
            <div class="absolute w-3 h-3 bg-blue-500 rounded-full -left-[6.5px] top-1.5 ring-4 ring-slate-900"></div>
            <h3 class="text-lg font-medium text-slate-200">Bachelor of Science in Information Technology (BSIT-III)</h3>
            <p class="text-blue-400 mt-1">Caraga State University</p>
            <p class="text-sm text-slate-400 mt-2">Specializing in software engineering, database security architecture, and systems integration.</p>
          </div>
        </div>

        <!-- My Certificate Card -->
        <div class="bg-slate-800/50 border border-slate-700/50 rounded-2xl p-6">
          <h2 class="text-xl font-semibold text-white mb-6 flex items-center gap-2">
            My Certificates
          </h2>
          <ul class="space-y-4">
            <li
              v-for="cert in certificates"
              :key="cert.id"
              class="flex flex-col gap-1 pb-3 border-b border-slate-700/50 last:border-b-0 last:pb-0"
            >
              <button
                type="button"
                @click="selectedCert = cert"
                class="text-left text-blue-400 hover:text-blue-300 font-medium underline underline-offset-4 decoration-blue-400/70 transition-colors cursor-pointer"
              >
                {{ cert.label }}
              </button>
              <span class="text-xs text-slate-400">
                {{ cert.issuer }} &bull; Issued {{ cert.date }}
              </span>
            </li>
          </ul>
        </div>
      </div>
      
      <!-- Right Column -->
      <div class="lg:col-span-2 space-y-10">
        <section>
          <h2 class="text-xl font-semibold text-white mb-6">Technical Skills</h2>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <SkillCard 
              title="Frontend Development" 
              description="Building responsive, scalable web applications with modern component-based architecture."
              :tags="['Vue 3', 'Nuxt.js', 'Tailwind CSS']"
            />
            <SkillCard 
              title="Backend & APIs" 
              description="Designing robust REST APIs and scalable backend architectures for data-intensive apps."
              :tags="['Node.js', 'NestJS', 'Laravel']"
            />
            <SkillCard 
              title="Database Administration" 
              description="Structuring relational data, implementing RBAC security models, and writing stored procedures."
              :tags="['PostgreSQL', 'SQLite']"
            />
            <SkillCard 
              title="Core Engineering" 
              description="Solid foundation in C/C++ memory management, low-level algorithms, and data structures."
              :tags="['C/C++', 'Java', 'Algorithms', 'Logic']"
            />
          </div>
        </section>
        
        <section class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div class="bg-slate-800/30 rounded-2xl p-6 border border-slate-700/50">
            <h2 class="text-xl font-semibold text-white mb-4">Interests</h2>
            <ul class="space-y-3">
              <li class="flex items-center gap-3 text-slate-300">Astrophotography & Manual DSLR shooting</li>
              <li class="flex items-center gap-3 text-slate-300">Philosophy and Ethics</li>
              <li class="flex items-center gap-3 text-slate-300">Cooking</li>
            </ul>
          </div>
          
          <div class="bg-slate-800/30 rounded-2xl p-6 border border-slate-700/50">
            <h2 class="text-xl font-semibold text-white mb-4">Hobbies</h2>
            <div class="flex flex-wrap gap-3">
              <span class="px-4 py-2 bg-slate-800 rounded-lg text-sm text-slate-300 border border-slate-700">📸 Photography</span>
              <span class="px-4 py-2 bg-slate-800 rounded-lg text-sm text-slate-300 border border-slate-700">🎮 Video games</span>
              <span class="px-4 py-2 bg-slate-800 rounded-lg text-sm text-slate-300 border border-slate-700">♟️ Chess</span>
              <span class="px-4 py-2 bg-slate-800 rounded-lg text-sm text-slate-300 border border-slate-700">✒️ Writing</span>
            </div>
          </div>
        </section>
      </div>
    </div>

    <!-- Certificate Preview Modal -->
    <div
      v-if="selectedCert"
      @click.self="selectedCert = null"
      class="fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4"
    >
      <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-3xl w-full overflow-hidden shadow-2xl">
        <div class="flex items-center justify-between px-6 py-4 border-b border-slate-800">
          <div>
            <h3 class="text-lg font-semibold text-white">{{ selectedCert.title }}</h3>
            <p class="text-xs text-slate-400">
              {{ selectedCert.issuer }} &bull; ID: {{ selectedCert.id }} &bull; {{ selectedCert.date }}
            </p>
          </div>
          <button
            type="button"
            @click="selectedCert = null"
            aria-label="Close certificate preview"
            class="text-slate-400 hover:text-white p-1.5 rounded-lg hover:bg-slate-800 transition-colors"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <div class="p-4 bg-slate-950/60 flex justify-center">
          <img
            :src="selectedCert.image"
            :alt="selectedCert.title"
            class="max-h-[75vh] w-auto rounded-lg object-contain"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const selectedCert = ref(null)

const certificates = [
  {
    id: 'CC-JRYYLVEF',
    label: 'HTML Certificate',
    title: 'Introduction to HTML',
    issuer: 'Sololearn',
    date: '25 September, 2026',
    image: '/certificates/HTML.png'
  },
  {
    id: 'CC-IMTSJS81',
    label: 'CSS Certificate',
    title: 'Introduction to CSS',
    issuer: 'Sololearn',
    date: '03 October, 2026',
    image: '/certificates/CSS.png'
  },
  {
    id: 'CC-VOEVSMZS',
    label: 'JavaScript Certificate',
    title: 'Introduction to JavaScript',
    issuer: 'Sololearn',
    date: '16 October, 2026',
    image: '/certificates/JavaScript.png'
  },
  {
    id: 'DICT-ITU-Py',
    label: 'Python Certificate',
    title: 'Python Essentials 1',
    issuer: 'DICT-ITU DTC Initiative',
    date: '20 March, 2026',
    image: '/certificates/Python Essentials.png'
  },
  {
    id: 'DICT-ITU-C++',
    label: 'C++ Certificate',
    title: 'C++ Essentials 1',
    issuer: 'DICT-ITU DTC Initiative',
    date: '21 March, 2026',
    image: '/certificates/C-Plus2 Essentials.png'
  }
]

const handleKeydown = (e) => {
  if (e.key === 'Escape') {
    selectedCert.value = null
  }
}

onMounted(() => window.addEventListener('keydown', handleKeydown))
onUnmounted(() => window.removeEventListener('keydown', handleKeydown))
</script>