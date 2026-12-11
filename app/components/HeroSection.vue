<template>
  <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-32 flex flex-col md:flex-row items-center">
    <div class="md:w-3/5 md:pr-12 text-center md:text-left mb-12 md:mb-0">
      <div class="inline-block px-3 py-1 rounded-full bg-blue-500/10 text-blue-400 text-sm font-semibold mb-6 border border-blue-500/20">
        Available for Web & Event Projects
      </div>
      <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold text-white leading-tight mb-4">
        Hi, I'm <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-indigo-500">Jovan Krizstian</span>
      </h1>
      <h2 class="text-xl md:text-2xl text-slate-300 font-medium mb-6">
        Information Technology Student & Full-Stack Developer
      </h2>
      <p class="text-slate-400 text-lg mb-8 max-w-2xl leading-relaxed">
        I specialize in software engineering, relational database design, and modern web development. From optimizing low-level algorithms to deploying responsive Nuxt & Vue applications, I love translating complex problems into elegant, real-world solutions.
      </p>
      <div class="flex flex-wrap items-center justify-center md:justify-start gap-3">
        <NuxtLink
          to="/profile"
          class="px-6 py-3.5 rounded-lg bg-blue-600 hover:bg-blue-500 text-white font-medium shadow-lg shadow-blue-500/30 transition-all duration-200 inline-flex items-center justify-center gap-2"
        >
          Explore My Profile
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path>
          </svg>
        </NuxtLink>
        <NuxtLink
          to="/projects"
          class="px-6 py-3.5 rounded-lg bg-slate-800/70 hover:bg-slate-800 text-slate-200 hover:text-white border border-slate-700 hover:border-blue-500/60 font-medium transition-all duration-200 inline-flex items-center justify-center"
        >
          View Projects
        </NuxtLink>
        <NuxtLink
          to="/contacts"
          class="px-6 py-3.5 rounded-lg bg-slate-800/70 hover:bg-slate-800 text-slate-200 hover:text-white border border-slate-700 hover:border-blue-500/60 font-medium transition-all duration-200 inline-flex items-center justify-center"
        >
          Contact Me
        </NuxtLink>
      </div>
    </div>
    
    <div class="md:w-2/5 flex justify-center">
      <div class="relative w-64 h-64 md:w-80 md:h-80">
        <div class="absolute inset-0 bg-gradient-to-br from-blue-500 to-indigo-600 rounded-full blur-2xl opacity-20 animate-pulse"></div>
        <div class="relative w-full h-full rounded-full border-4 border-slate-800 bg-slate-800 overflow-hidden shadow-2xl flex items-center justify-center">
          <img src="/jovan.png" alt="Jovan Krizstian" class="w-full h-full object-cover" />
        </div>
        <div class="absolute bottom-4 right-4 bg-slate-800 border border-slate-700 p-3 rounded-2xl shadow-xl flex items-center gap-3">
          <div class="w-3 h-3 bg-green-500 rounded-full animate-ping"></div>
          <span class="text-sm font-medium text-slate-200">Open to Work</span>
        </div>
      </div>
    </div>
  </section>
</template>