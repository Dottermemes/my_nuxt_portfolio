<template>
  <div class="bg-slate-800/50 border border-slate-700/50 rounded-xl p-6 hover:bg-slate-800 hover:border-blue-500/30 transition-all group">
    <div class="w-12 h-12 rounded-lg bg-slate-900 flex items-center justify-center mb-4 text-blue-400 group-hover:text-blue-300 group-hover:scale-110 transition-transform">
      <slot name="icon">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
      </slot>
    </div>
    <h3 class="text-lg font-bold text-slate-100 mb-2">{{ title }}</h3>
    <p class="text-sm text-slate-400 leading-relaxed">{{ description }}</p>
    <div class="mt-4 flex flex-wrap gap-2">
      <span v-for="tag in tags" :key="tag" class="px-2 py-1 bg-slate-900 border border-slate-700 rounded text-xs text-slate-300">
        {{ tag }}
      </span>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: { type: String, required: true },
  description: { type: String, required: true },
  tags: { type: Array, default: () => [] }
})
</script>