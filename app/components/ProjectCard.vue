<template>
  <article
    role="button"
    tabindex="0"
    :aria-label="`View details for ${title}`"
    @click="emit('select')"
    @keydown.enter.prevent="emit('select')"
    @keydown.space.prevent="emit('select')"
    class="group relative aspect-video w-full rounded-2xl border border-slate-700/60 bg-slate-800/80 overflow-hidden cursor-pointer transition-all duration-300 ease-out hover:scale-[1.03] hover:z-10 hover:border-blue-500/60 hover:shadow-xl hover:shadow-blue-500/10 focus-within:scale-[1.03] focus-within:z-10 focus-within:border-blue-500/60 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
  >
    <!-- Full-Bleed Project Screenshot -->
    <img
      v-if="!imageError"
      :src="image"
      :alt="`${title} preview`"
      @error="imageError = true"
      class="w-full h-full object-cover object-top"
    />

    <!-- Graceful Fallback if Image Is Missing -->
    <div
      v-else
      class="w-full h-full bg-gradient-to-br from-slate-800 via-slate-900 to-slate-950 flex flex-col items-center justify-center gap-2 text-slate-500"
    >
      <svg class="w-10 h-10 opacity-60" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
      </svg>
      <span class="text-xs font-medium tracking-wide uppercase">Preview Unavailable</span>
    </div>

    <!-- Bottom Dark Gradient Overlay -->
    <div
      aria-hidden="true"
      class="pointer-events-none absolute inset-0 bg-gradient-to-t from-slate-950/95 via-slate-950/50 to-transparent"
    />

    <!-- Bottom-Left Project Details -->
    <div class="absolute inset-x-0 bottom-0 p-5 sm:p-6 flex flex-col items-start gap-2.5">
      <h2 class="text-lg sm:text-xl font-bold text-white tracking-tight leading-snug drop-shadow-sm">
        {{ title }}
      </h2>
      <a
        v-if="hasValidRepoUrl"
        :href="repoUrl"
        target="_blank"
        rel="noopener noreferrer"
        @click.stop
        @keydown.enter.stop
        @keydown.space.stop
        class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-slate-900/80 hover:bg-slate-800 border border-slate-700/80 hover:border-blue-500/60 text-xs sm:text-sm font-medium text-slate-200 hover:text-blue-400 backdrop-blur-sm transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
      >
        <svg class="w-4 h-4 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
        </svg>
        <span>{{ repoLabel }}</span>
        <svg class="w-3.5 h-3.5 opacity-70" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
        </svg>
      </a>
      <span
        v-else
        class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/80 text-xs sm:text-sm font-medium text-slate-400 backdrop-blur-sm"
      >
        <svg class="w-4 h-4 flex-shrink-0 opacity-70" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
        </svg>
        <span>{{ repoLabel }}</span>
      </span>
    </div>
  </article>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  title: {
    type: String,
    required: true
  },
  image: {
    type: String,
    required: true
  },
  repoUrl: {
    type: String,
    required: true
  },
  repoLabel: {
    type: String,
    default: 'GitHub Repository'
  }
})

const emit = defineEmits(['select'])

const imageError = ref(false)
const hasValidRepoUrl = computed(() => {
  return typeof props.repoUrl === 'string' && /^https?:\/\//i.test(props.repoUrl.trim())
})
</script>
