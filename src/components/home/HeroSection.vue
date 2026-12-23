<template>
  <section 
    class="py-12 sm:py-16 md:py-20 lg:py-24 relative overflow-hidden bg-cover bg-center bg-no-repeat"
    :style="{ backgroundImage: 'url(/images/stone-field.jpg)' }"
  >
    <!-- Dark overlay -->
    <div class="absolute inset-0 bg-black bg-opacity-70"></div>
    
    <div class="container relative z-10">
      <div class="max-w-4xl">
        <!-- "Simple." stays whole so it never splits off mid-word; the first
             sentence is too long to hold on one line on a phone, so it wraps
             normally. Keep the span on the same line as the text before it:
             Vue drops whitespace between tags when it holds a newline. -->
        <!-- Line height rides on each size (/tight): text-5xl and text-6xl set
             line-height 1 themselves, which overrode a separate leading-* and
             let the q of "equipment" touch the k of "talk". -->
        <h1 class="text-3xl/tight sm:text-4xl/tight md:text-5xl/tight lg:text-6xl/tight font-bold mb-6 text-white text-balance">
          Make your equipment and your apps talk. <span class="whitespace-nowrap">Simple.</span>
        </h1>

        <p class="text-lg sm:text-xl md:text-2xl mb-8 text-gray-200 font-light leading-relaxed max-w-3xl text-pretty">
          One open-source platform for everything from the door controllers, sensors
          and machines on your sites to the cloud services you log into separately today. It
          starts as a single program, and nothing gets ripped out to make room for it.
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
 * Leads with concrete nouns; the architecture belongs to "What it is" below.
 * The equipment named is an example, not the scope, so do not narrow it to
 * buildings. Name a vendor on this site only once a recipe for it ships.
 *
 * "Simple." is about how it starts, which the subhead says. It is not a claim
 * that a full deployment has few parts.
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
