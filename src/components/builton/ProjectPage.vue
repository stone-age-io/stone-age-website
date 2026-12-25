<template>
  <div>
    <!-- Project hero -->
    <section class="py-16 sm:py-20 md:py-24" :style="{ backgroundColor: 'var(--color-background-alt)' }">
      <div class="container">
        <div class="max-w-3xl">
          <a href="/built-on" class="inline-flex items-center text-sm mb-6 opacity-70 hover:opacity-100 transition-opacity" :style="{ color: 'var(--color-content-secondary)' }">
            <i class="pi pi-arrow-left mr-2 text-xs"></i>
            Built on Stone-Age
          </a>

          <p
            v-if="project.kind"
            class="text-sm font-semibold uppercase tracking-wide mb-3"
            :style="{ color: 'var(--color-primary)' }"
          >
            {{ project.kind }}
          </p>
          <h1 class="text-3xl sm:text-4xl md:text-5xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            {{ project.name }}
          </h1>

          <p class="text-lg sm:text-xl mb-8 leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
            {{ project.tagline }}
          </p>

          <div class="flex flex-col sm:flex-row flex-wrap gap-4">
            <a
              :href="project.github"
              class="btn btn-primary w-full sm:w-auto px-6 py-3"
              target="_blank"
              rel="noopener noreferrer"
              :aria-label="`View ${project.name} on GitHub`"
            >
              <i class="pi pi-github mr-2"></i>
              View on GitHub
            </a>
            <a
              v-if="project.docs"
              :href="project.docs"
              class="btn btn-outlined w-full sm:w-auto px-6 py-3"
              target="_blank"
              rel="noopener noreferrer"
              :aria-label="`Read ${project.name} documentation`"
            >
              <i class="pi pi-file mr-2"></i>
              Documentation
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- What it is -->
    <section class="section" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl">
          <p
            v-for="(paragraph, index) in project.description"
            :key="`desc-${index}`"
            class="text-base sm:text-lg leading-relaxed mb-4"
            :style="{ color: 'var(--color-content-secondary)' }"
          >
            {{ paragraph }}
          </p>
        </div>

        <!-- Optional image: a screenshot, or a recording of the project in use.
             It links to the full-size file, because a console is hard to read
             at column width. -->
        <figure v-if="project.image" class="project-figure mt-10">
          <a :href="imageSrc" target="_blank" rel="noopener" :aria-label="`Open the ${project.name} image at full size`">
            <img
              :src="imageSrc"
              :alt="project.image.alt"
              :width="project.image.width"
              :height="project.image.height"
              loading="lazy"
              class="block w-full h-auto"
            />
          </a>
          <figcaption
            v-if="project.image.caption"
            class="text-xs px-4 py-3"
            :style="{ color: 'var(--color-content-secondary)' }"
          >
            {{ project.image.caption }}
          </figcaption>
        </figure>
      </div>
    </section>

    <!-- Features -->
    <section class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6" :class="{ 'lg:grid-cols-3': project.features.length % 2 || project.features.length > 4 }">
          <div v-for="(feature, index) in project.features" :key="`feature-${index}`" class="tech-card">
            <div class="tech-card-body">
              <div class="flex items-center mb-3">
                <i :class="`pi ${feature.icon}`" class="text-xl mr-3" :style="{ color: feature.color || 'var(--color-primary)' }"></i>
                <h3 class="text-lg font-semibold" :style="{ color: 'var(--color-content-primary)' }">{{ feature.title }}</h3>
              </div>
              <p class="text-sm leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
                {{ feature.text }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Optional code example -->
    <section v-if="project.codeExample" class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl mx-auto">
          <h2 class="text-2xl font-bold mb-4 text-center" :style="{ color: 'var(--color-content-primary)' }">
            {{ project.codeExample.title }}
          </h2>
          <pre class="code-block"><code>{{ project.codeExample.code }}</code></pre>
        </div>
      </div>
    </section>

    <!-- How it uses Stone-Age -->
    <section class="section" :style="{ backgroundColor: 'var(--color-background-alt)' }">
      <div class="container">
        <div class="max-w-3xl mx-auto">
          <h2 class="text-2xl sm:text-3xl font-bold mb-6 text-center" :style="{ color: 'var(--color-content-primary)' }">
            {{ project.stoneAge.title }}
          </h2>
          <ul class="space-y-4">
            <li
              v-for="(point, index) in project.stoneAge.points"
              :key="`sa-${index}`"
              class="flex items-start"
            >
              <i class="pi pi-check-circle text-green-500 mr-3 mt-1 flex-shrink-0"></i>
              <span :style="{ color: 'var(--color-content-secondary)' }">{{ point }}</span>
            </li>
          </ul>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
/**
 * ProjectPage — shared layout for "Built on Stone-Age" project pages.
 * Data-driven: each page passes a `project` object (same spirit as the
 * EntitySpec pattern in stone-cli — one shape, many instances).
 *
 * `image.srcDark` is optional: set it when the project has a dark theme, and
 * recapture both together. Without it, `image.src` is shown in both themes.
 */
import { computed } from 'vue';
import { useTheme } from '@/composables/useTheme';

const props = defineProps({
  project: {
    type: Object,
    required: true,
  },
});

const { isDarkMode } = useTheme();
const imageSrc = computed(() => {
  const image = props.project.image;
  return (isDarkMode.value && image?.srcDark) || image?.src;
});
</script>

<style scoped>
.project-figure {
  @apply rounded-lg overflow-hidden max-w-4xl;
  background-color: var(--color-background-alt);
  border: 1px solid var(--color-border-primary);
}

.code-block {
  @apply rounded-lg p-5 overflow-x-auto text-sm leading-relaxed font-mono;
  background-color: #12161D;
  color: #E7EBF2;
  border: 1px solid var(--color-border-primary);
}
</style>
