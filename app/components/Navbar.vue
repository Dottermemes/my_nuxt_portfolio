<template>
  <!-- Mobile Top Bar -->
  <header class="lg:hidden fixed top-0 inset-x-0 z-30 h-16 bg-slate-900/80 backdrop-blur-md border-b border-slate-800 px-4 flex items-center justify-between">
    <div class="flex items-center gap-3">
      <button
        type="button"
        @click="isMobileMenuOpen = !isMobileMenuOpen"
        :aria-expanded="isMobileMenuOpen"
        aria-controls="sidebar-navigation"
        aria-label="Open navigation menu"
        class="p-2 -ml-2 rounded-lg text-slate-300 hover:text-white hover:bg-slate-800/60 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 transition-colors"
      >
        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path v-if="!isMobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      <NuxtLink to="/" class="text-xl font-bold text-white tracking-tight">
        Rom<span class="text-blue-500">.dev</span>
      </NuxtLink>
    </div>
  </header>

  <!-- Mobile Backdrop Overlay -->
  <Transition
    enter-active-class="transition-opacity duration-200 ease-out"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition-opacity duration-150 ease-in"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div
      v-if="isMobileMenuOpen"
      @click="closeMobileMenu"
      aria-hidden="true"
      class="fixed inset-0 z-40 bg-slate-950/70 backdrop-blur-sm lg:hidden"
    />
  </Transition>

  <!-- Fixed Desktop Sidebar / Mobile Slide-Out Drawer -->
  <aside
    id="sidebar-navigation"
    :class="[
      isMobileMenuOpen ? 'translate-x-0' : '-translate-x-full',
      isCollapsed ? 'lg:w-[72px]' : 'lg:w-60',
      'fixed inset-y-0 left-0 z-40 lg:z-30 w-60 bg-slate-900/95 backdrop-blur-md border-r border-slate-800 flex flex-col transform transition-[transform,width] duration-200 ease-in-out lg:translate-x-0'
    ]"
  >
    <!-- Brand Header & Desktop Collapse Toggle -->
    <div class="h-16 px-4 flex items-center justify-between border-b border-slate-800 flex-shrink-0">
      <div class="flex items-center min-w-0">
        <button
          type="button"
          @click="emit('toggle-collapse')"
          :aria-expanded="!isCollapsed"
          aria-controls="sidebar-navigation"
          :aria-label="isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
          :title="isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
          class="hidden lg:inline-flex items-center justify-center w-10 h-10 flex-shrink-0 rounded-lg text-slate-300 hover:text-white hover:bg-slate-800/60 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 transition-colors"
        >
          <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <NuxtLink
          to="/"
          @click="closeMobileMenu"
          :class="[
            'text-xl font-bold text-white tracking-tight whitespace-nowrap transition-all duration-200 pl-2 lg:pl-0',
            isCollapsed
              ? 'lg:ml-0 lg:w-0 lg:opacity-0 lg:overflow-hidden lg:pointer-events-none'
              : 'lg:ml-3 lg:opacity-100'
          ]"
        >
          Rom<span class="text-blue-500">.dev</span>
        </NuxtLink>
      </div>

      <button
        type="button"
        @click="closeMobileMenu"
        aria-label="Close navigation menu"
        class="lg:hidden p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 transition-colors"
      >
        <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Navigation Links -->
    <nav
      aria-label="Main navigation"
      :class="[
        'flex-1 px-3 py-4 space-y-1.5',
        isCollapsed ? 'overflow-y-auto lg:overflow-visible' : 'overflow-y-auto'
      ]"
    >
      <NuxtLink
        to="/"
        @click="closeMobileMenu"
        :aria-label="isCollapsed ? 'Home' : undefined"
        :class="[
          'group relative flex items-center px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors',
          isActive('/')
            ? 'text-blue-500 bg-slate-800/50'
            : 'text-slate-300 hover:text-blue-400 hover:bg-slate-800/40'
        ]"
      >
        <svg class="w-5 h-5 flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
        </svg>
        <span
          :class="[
            'whitespace-nowrap transition-all duration-200',
            isCollapsed
              ? 'ml-3 lg:ml-0 lg:w-0 lg:opacity-0 lg:overflow-hidden lg:pointer-events-none'
              : 'ml-3 lg:opacity-100'
          ]"
        >
          Home
        </span>
        <span
          v-if="isCollapsed"
          aria-hidden="true"
          class="hidden lg:block absolute left-full ml-3 top-1/2 -translate-y-1/2 px-2.5 py-1.5 rounded-md bg-slate-800 text-slate-100 text-xs font-medium border border-slate-700 shadow-lg whitespace-nowrap opacity-0 pointer-events-none group-hover:opacity-100 group-focus-visible:opacity-100 transition-opacity duration-150 z-50"
        >
          Home
        </span>
      </NuxtLink>

      <NuxtLink
        to="/profile"
        @click="closeMobileMenu"
        :aria-label="isCollapsed ? 'Profile' : undefined"
        :class="[
          'group relative flex items-center px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors',
          isActive('/profile')
            ? 'text-blue-500 bg-slate-800/50'
            : 'text-slate-300 hover:text-blue-400 hover:bg-slate-800/40'
        ]"
      >
        <svg class="w-5 h-5 flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
        </svg>
        <span
          :class="[
            'whitespace-nowrap transition-all duration-200',
            isCollapsed
              ? 'ml-3 lg:ml-0 lg:w-0 lg:opacity-0 lg:overflow-hidden lg:pointer-events-none'
              : 'ml-3 lg:opacity-100'
          ]"
        >
          Profile
        </span>
        <span
          v-if="isCollapsed"
          aria-hidden="true"
          class="hidden lg:block absolute left-full ml-3 top-1/2 -translate-y-1/2 px-2.5 py-1.5 rounded-md bg-slate-800 text-slate-100 text-xs font-medium border border-slate-700 shadow-lg whitespace-nowrap opacity-0 pointer-events-none group-hover:opacity-100 group-focus-visible:opacity-100 transition-opacity duration-150 z-50"
        >
          Profile
        </span>
      </NuxtLink>

      <NuxtLink
        to="/projects"
        @click="closeMobileMenu"
        :aria-label="isCollapsed ? 'Projects' : undefined"
        :class="[
          'group relative flex items-center px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors',
          isActive('/projects')
            ? 'text-blue-500 bg-slate-800/50'
            : 'text-slate-300 hover:text-blue-400 hover:bg-slate-800/40'
        ]"
      >
        <svg class="w-5 h-5 flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-6l-2-2H5a2 2 0 00-2 2z" />
        </svg>
        <span
          :class="[
            'whitespace-nowrap transition-all duration-200',
            isCollapsed
              ? 'ml-3 lg:ml-0 lg:w-0 lg:opacity-0 lg:overflow-hidden lg:pointer-events-none'
              : 'ml-3 lg:opacity-100'
          ]"
        >
          Projects
        </span>
        <span
          v-if="isCollapsed"
          aria-hidden="true"
          class="hidden lg:block absolute left-full ml-3 top-1/2 -translate-y-1/2 px-2.5 py-1.5 rounded-md bg-slate-800 text-slate-100 text-xs font-medium border border-slate-700 shadow-lg whitespace-nowrap opacity-0 pointer-events-none group-hover:opacity-100 group-focus-visible:opacity-100 transition-opacity duration-150 z-50"
        >
          Projects
        </span>
      </NuxtLink>

      <NuxtLink
        to="/contacts"
        @click="closeMobileMenu"
        :aria-label="isCollapsed ? 'Contacts' : undefined"
        :class="[
          'group relative flex items-center px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors',
          isActive('/contacts')
            ? 'text-blue-500 bg-slate-800/50'
            : 'text-slate-300 hover:text-blue-400 hover:bg-slate-800/40'
        ]"
      >
        <svg class="w-5 h-5 flex-shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
        </svg>
        <span
          :class="[
            'whitespace-nowrap transition-all duration-200',
            isCollapsed
              ? 'ml-3 lg:ml-0 lg:w-0 lg:opacity-0 lg:overflow-hidden lg:pointer-events-none'
              : 'ml-3 lg:opacity-100'
          ]"
        >
          Contacts
        </span>
        <span
          v-if="isCollapsed"
          aria-hidden="true"
          class="hidden lg:block absolute left-full ml-3 top-1/2 -translate-y-1/2 px-2.5 py-1.5 rounded-md bg-slate-800 text-slate-100 text-xs font-medium border border-slate-700 shadow-lg whitespace-nowrap opacity-0 pointer-events-none group-hover:opacity-100 group-focus-visible:opacity-100 transition-opacity duration-150 z-50"
        >
          Contacts
        </span>
      </NuxtLink>
    </nav>
  </aside>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'

defineProps({
  isCollapsed: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['toggle-collapse'])

const route = useRoute()
const isMobileMenuOpen = ref(false)

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const isActive = (path) => {
  if (path === '/') {
    return route.path === '/'
  }
  return route.path === path || route.path.startsWith(`${path}/`)
}

const handleKeydown = (e) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

watch(() => route.fullPath, () => {
  closeMobileMenu()
})

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})
</script>