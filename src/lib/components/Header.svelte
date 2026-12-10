<script>
  const navLinks = ['Home', 'About', 'Education', 'Skills', 'Projects', 'Certificates', 'Contact'];

  let isMenuOpen = $state(false);
</script>

<nav class="fixed w-full z-50 bg-slate-900/90 backdrop-blur-sm text-white shadow-md transition-all">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex items-center justify-between h-16">

      <!-- Logo -->
      <a href="#home" class="font-bold text-xl flex items-center gap-2">
        <i class="fas fa-laptop-code text-blue-500"></i>
        My Portfolio
      </a>

      <!-- Desktop Menu -->
      <div class="hidden md:block">
        <div class="ml-10 flex items-baseline space-x-4">
          {#each navLinks as link}
            <a
              href="#{link.toLowerCase()}"
              class="hover:text-blue-400 px-3 py-2 rounded-md text-sm font-medium transition-colors"
            >
              {link}
            </a>
          {/each}
        </div>
      </div>

      <!-- Mobile Button -->
      <div class="md:hidden">
        <button
          onclick={() => (isMenuOpen = !isMenuOpen)}
          aria-label="Toggle navigation menu"
          class="p-2 rounded-md text-gray-400 hover:text-white focus:outline-none transition-colors"
        >
          <i class="fas {isMenuOpen ? 'fa-times' : 'fa-bars'} text-xl"></i>
        </button>
      </div>

    </div>
  </div>

  <!-- Mobile Menu -->
  {#if isMenuOpen}
    <div class="md:hidden bg-slate-800 shadow-xl border-t border-slate-700">
      <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
        {#each navLinks as link}
          <a
            href="#{link.toLowerCase()}"
            onclick={() => (isMenuOpen = false)}
            class="block px-3 py-2 rounded-md text-base font-medium hover:bg-slate-700 hover:text-blue-400 transition-colors"
          >
            {link}
          </a>
        {/each}
      </div>
    </div>
  {/if}
</nav>