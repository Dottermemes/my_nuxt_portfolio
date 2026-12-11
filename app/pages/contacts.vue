<template>
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <div class="mb-12">
      <h1 class="text-3xl md:text-4xl font-bold text-white mb-4">Contacts</h1>
      <div class="h-1 w-20 bg-blue-500 rounded-full"></div>
    </div>

    <!-- Section 1: Social Cards -->
    <section aria-labelledby="socials-heading">
      <h2 id="socials-heading" class="text-xl font-semibold text-white mb-6">
        Where can you find me
      </h2>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
        <a
          v-for="social in socials"
          :key="social.id"
          :href="social.url"
          target="_blank"
          rel="noopener noreferrer"
          class="group relative flex flex-col justify-between gap-6 rounded-2xl border border-slate-700/60 bg-slate-800/50 p-6 transition-all duration-300 ease-out hover:scale-[1.03] hover:z-10 hover:border-blue-500/60 hover:shadow-xl hover:shadow-blue-500/10 focus-visible:scale-[1.03] focus-visible:z-10 focus-visible:border-blue-500/60 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500"
        >
          <div class="flex items-start justify-between">
            <div class="w-12 h-12 rounded-xl bg-slate-900 border border-slate-700/70 flex items-center justify-center text-slate-100 group-hover:text-blue-400 group-hover:border-blue-500/40 transition-colors">
              <!-- GitHub Logo -->
              <svg
                v-if="social.id === 'github'"
                class="w-6 h-6"
                fill="currentColor"
                viewBox="0 0 24 24"
                aria-hidden="true"
              >
                <path fill-rule="evenodd" clip-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
              </svg>

              <!-- Instagram Logo -->
              <svg
                v-else-if="social.id === 'instagram'"
                class="w-6 h-6"
                fill="currentColor"
                viewBox="0 0 24 24"
                aria-hidden="true"
              >
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z" />
              </svg>

              <!-- Discord Logo -->
              <svg
                v-else-if="social.id === 'discord'"
                class="w-6 h-6"
                fill="currentColor"
                viewBox="0 0 24 24"
                aria-hidden="true"
              >
                <path d="M20.317 4.37a19.791 19.791 0 00-4.885-1.515.074.074 0 00-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 00-5.487 0 12.64 12.64 0 00-.617-1.25.077.077 0 00-.079-.037A19.736 19.736 0 003.677 4.37a.07.07 0 00-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 00.031.057 19.9 19.9 0 005.993 3.03.078.078 0 00.084-.028c.462-.63.874-1.295 1.226-1.994.021-.041.001-.09-.041-.106a13.107 13.107 0 01-1.872-.892.077.077 0 01-.008-.128 10.2 10.2 0 00.372-.292.074.074 0 01.077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 01.078.01c.12.098.246.198.373.292a.077.077 0 01-.006.127 12.299 12.299 0 01-1.873.892.077.077 0 00-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 00.084.028 19.839 19.839 0 006.002-3.03.077.077 0 00.032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 00-.031-.028zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.955-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z" />
              </svg>
            </div>

            <svg
              class="w-4 h-4 text-slate-500 group-hover:text-blue-400 transition-colors"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
              aria-hidden="true"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
            </svg>
          </div>

          <div>
            <h3 class="text-lg font-bold text-white group-hover:text-blue-400 transition-colors">
              {{ social.name }}
            </h3>
            <p class="text-sm text-slate-400 mt-1">
              {{ social.subLabel }}
            </p>
          </div>
        </a>
      </div>
    </section>

    <!-- Section 2: Direct Contact Card -->
    <section aria-labelledby="direct-contact-heading" class="mt-12">
      <div class="bg-slate-800/50 border border-slate-700/50 rounded-2xl p-6 sm:p-8">
        <h2 id="direct-contact-heading" class="text-xl font-semibold text-white mb-6">
          Direct Contact
        </h2>

        <ul class="divide-y divide-slate-700/50">
          <!-- Email -->
          <li class="py-4 first:pt-0 last:pb-0 flex items-center gap-4">
            <div class="w-10 h-10 rounded-lg bg-slate-900 border border-slate-700/70 flex items-center justify-center text-blue-400 flex-shrink-0">
              <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs font-medium uppercase tracking-wider text-slate-400">
                Email
              </div>
              <a
                :href="`mailto:${contactDetails.email}`"
                class="text-slate-200 hover:text-blue-400 font-medium transition-colors break-all"
              >
                {{ contactDetails.email }}
              </a>
            </div>
          </li>

          <!-- Phone Number -->
          <li class="py-4 first:pt-0 last:pb-0 flex items-center gap-4">
            <div class="w-10 h-10 rounded-lg bg-slate-900 border border-slate-700/70 flex items-center justify-center text-blue-400 flex-shrink-0">
              <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs font-medium uppercase tracking-wider text-slate-400">
                Phone Number
              </div>
              <a
                :href="phoneHref"
                class="text-slate-200 hover:text-blue-400 font-medium transition-colors"
              >
                {{ contactDetails.phone }}
              </a>
            </div>
          </li>

          <!-- Facebook -->
          <li class="py-4 first:pt-0 last:pb-0 flex items-center gap-4">
            <div class="w-10 h-10 rounded-lg bg-slate-900 border border-slate-700/70 flex items-center justify-center text-blue-400 flex-shrink-0">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                <path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z" />
              </svg>
            </div>
            <div class="min-w-0">
              <div class="text-xs font-medium uppercase tracking-wider text-slate-400">
                Facebook
              </div>
              <a
                :href="contactDetails.facebook.url"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 text-slate-200 hover:text-blue-400 font-medium transition-colors break-all"
              >
                <span>{{ contactDetails.facebook.label }}</span>
                <svg class="w-3.5 h-3.5 flex-shrink-0 opacity-70" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
              </a>
            </div>
          </li>
        </ul>
      </div>
    </section>
  </div>
</template>

<script setup>
const socials = [
  {
    id: 'github',
    name: 'GitHub',
    subLabel: '@Dottermemes',
    url: 'https://github.com/Dottermemes'
  },
  {
    id: 'instagram',
    name: 'Instagram',
    subLabel: '@rahhrom',
    url: 'https://www.instagram.com/rahhrom/'
  },
  {
    id: 'discord',
    name: 'Discord',
    subLabel: 'Join my Discord Server',
    url: 'https://discord.gg/bU2Rr8gxS'
  }
]

const contactDetails = {
  // TODO: Replace with your actual email address
  email: 'your.email@example.com',
  // TODO: Replace with your actual phone number
  phone: '+63 900 000 0000',
  facebook: {
    label: 'facebook.com/tortioncontortion',
    url: 'https://www.facebook.com/tortioncontortion'
  }
}

const phoneHref = `tel:${contactDetails.phone.replace(/[^\d+]/g, '')}`
</script>
