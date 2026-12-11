<template>
  <Transition name="project-modal">
    <div
      v-if="project"
      role="dialog"
      aria-modal="true"
      aria-labelledby="project-modal-title"
      @click.self="emit('close')"
      class="fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4 sm:p-6 overflow-y-auto"
    >
      <div
        class="project-modal-card relative max-w-2xl w-full bg-slate-900 border border-slate-700/80 rounded-2xl overflow-hidden shadow-2xl my-auto"
      >
        <!-- Top-Right Close Button -->
        <button
          type="button"
          @click="emit('close')"
          aria-label="Close project details"
          class="absolute top-3 right-3 z-10 p-2 rounded-lg bg-slate-950/75 hover:bg-slate-900 text-slate-300 hover:text-white border border-slate-700/70 backdrop-blur-sm transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
        >
          <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>

        <!-- Top Section: Full Unobstructed Project Screenshot -->
        <div class="aspect-video w-full bg-slate-950 overflow-hidden border-b border-slate-800">
          <img
            v-if="!imageError"
            :src="project.image"
            :alt="`${project.title} preview`"
            @error="imageError = true"
            class="w-full h-full object-cover object-top"
          />
          <div
            v-else
            class="w-full h-full bg-gradient-to-br from-slate-800 via-slate-900 to-slate-950 flex flex-col items-center justify-center gap-2 text-slate-500"
          >
            <svg class="w-12 h-12 opacity-60" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
            </svg>
            <span class="text-xs font-medium tracking-wide uppercase">Preview Unavailable</span>
          </div>
        </div>

        <!-- Bottom Section: Title, Description & GitHub Button -->
        <div class="p-6 sm:p-8 flex flex-col gap-4">
          <h2 id="project-modal-title" class="text-xl sm:text-2xl font-bold text-white tracking-tight">
            {{ project.title }}
          </h2>

          <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
            {{ project.description }}
          </p>

          <div class="pt-2 flex flex-wrap items-center gap-3">
            <a
              v-if="hasValidRepoUrl"
              :href="project.repoUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2.5 px-5 py-2.5 rounded-lg bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium shadow-lg shadow-blue-500/20 transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-400"
            >
              <svg class="w-4 h-4 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
              </svg>
              <span>View on GitHub</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
              </svg>
            </a>
            <span
              v-else
              class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-slate-800 border border-slate-700 text-slate-400 text-sm font-medium"
            >
              {{ project.repoLabel || 'Coming Soon' }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </Transition>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  project: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['close'])

const imageError = ref(false)

const hasValidRepoUrl = computed(() => {
  const url = props.project?.repoUrl
  return typeof url === 'string' && /^https?:\/\//i.test(url.trim())
})

const handleKeydown = (e) => {
  if (e.key === 'Escape' && props.project) {
    emit('close')
  }
}

watch(
  () => props.project,
  (newProject) => {
    imageError.value = false
    if (typeof document !== 'undefined') {
      document.body.style.overflow = newProject ? 'hidden' : ''
    }
  }
)

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  if (typeof document !== 'undefined') {
    document.body.style.overflow = ''
  }
})
</script>

<style scoped>
.project-modal-enter-active,
.project-modal-leave-active {
  transition: opacity 200ms ease;
}

.project-modal-enter-active .project-modal-card,
.project-modal-leave-active .project-modal-card {
  transition: transform 200ms ease, opacity 200ms ease;
}

.project-modal-enter-from,
.project-modal-leave-to {
  opacity: 0;
}

.project-modal-enter-from .project-modal-card,
.project-modal-leave-to .project-modal-card {
  opacity: 0;
  transform: scale(0.95) translateY(8px);
}
</style>
