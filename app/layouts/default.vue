<template>
  <div class="min-h-screen bg-slate-900 text-slate-100 flex flex-col font-sans selection:bg-blue-500 selection:text-white">
    <Navbar :is-collapsed="isCollapsed" @toggle-collapse="toggleSidebar" />
    <div
      :class="[
        'flex flex-col flex-1 min-h-screen overflow-x-clip transition-[padding] duration-200 ease-in-out',
        isCollapsed ? 'lg:pl-[72px]' : 'lg:pl-60'
      ]"
    >
      <main class="flex-grow pt-16 lg:pt-0">
        <slot />
      </main>
      <Footer />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Navbar from '~/components/Navbar.vue'
import Footer from '~/components/Footer.vue'

const SIDEBAR_STORAGE_KEY = 'sidebar-collapsed'
const isCollapsed = ref(false)

const toggleSidebar = () => {
  isCollapsed.value = !isCollapsed.value
  try {
    window.localStorage.setItem(SIDEBAR_STORAGE_KEY, String(isCollapsed.value))
  } catch {
    // Ignore storage errors (e.g. private browsing restrictions)
  }
}

onMounted(() => {
  try {
    if (window.localStorage.getItem(SIDEBAR_STORAGE_KEY) === 'true') {
      isCollapsed.value = true
    }
  } catch {
    // Ignore storage errors
  }
})
</script>