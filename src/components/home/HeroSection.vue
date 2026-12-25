<template>
  <section 
    class="py-12 sm:py-16 md:py-20 lg:py-24 relative overflow-hidden bg-cover bg-center bg-no-repeat"
    :style="{ backgroundImage: 'url(/images/stone-field.webp)' }"
  >
    <!-- Dark overlay -->
    <div class="absolute inset-0 bg-black bg-opacity-70"></div>
    
    <div class="container relative z-10">
      <div class="max-w-4xl">
        <!-- Line height rides on each size (/tight): text-5xl and text-6xl set
             line-height 1 themselves, which overrides a separate leading-* and
             lets descenders touch the line below. -->
        <h1 class="text-3xl/tight sm:text-4xl/tight md:text-5xl/tight lg:text-6xl/tight font-bold mb-6 text-white text-balance">
          Run equipment for many customers on one platform you own.
        </h1>

        <p class="text-lg sm:text-xl md:text-2xl mb-8 text-gray-200 font-light leading-relaxed max-w-3xl text-pretty">
          Every device you connect, such as a door controller or a site gateway, is one record
          that holds its inventory entry, login, messaging identity and network certificate.
          Customers are kept apart on the message bus and on the network. The platform is open
          source, and nothing gets ripped out to make room for it.
        </p>

        <p class="text-xs text-gray-400 uppercase tracking-widest mb-4 font-semibold">
          Where do you fit?
        </p>
        <div class="flex flex-col sm:flex-row flex-wrap gap-4">
          <a
            href="/for-integrators"
            class="btn w-full sm:w-auto px-8 py-3.5 text-lg font-semibold shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-0.5"
            style="background-color: white; color: var(--color-primary);"
            aria-label="For integrators and MSPs"
          >
            I run an integration business
          </a>
          <a
            href="/for-it-teams"
            class="btn btn-outlined w-full sm:w-auto px-8 py-3.5 text-lg"
            style="border-color: rgba(255,255,255,0.3); color: white; background-color: rgba(255,255,255,0.05);"
            aria-label="For IT and operations teams"
          >
            I run IT or operations for a facility
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
/**
 * Hero section.
 *
 * Speaks to integrators and MSPs first. It has to say that a device is one
 * record and that customers are kept apart. The index.html description and the
 * footer repeat this definition, so change them together.
 * The equipment named is an example, not the scope, so do not narrow it to
 * buildings. Name a vendor on this site only once a recipe for it ships.
 *
 * The two buttons lead to the audience pages.
 */
</script>

<style scoped>
/* Optional: Add a subtle text shadow to improve readability against complex backgrounds */
h1, p {
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}
</style>
