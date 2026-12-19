<template>
  <footer class="py-12 sm:py-16" style="background-color: var(--color-neutral); color: white;">
    <div class="container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-8 md:gap-6">
        <div>
          <h3 class="text-xl font-bold mb-4">
            <HomeLink class="hover:text-gray-300 transition-colors" aria-label="Stone-Age.io home">
              Stone-Age.io
            </HomeLink>
          </h3>
          <p class="text-gray-300">
            An open-source control plane for connected operations on infrastructure you own.
            Independent single-binary components, unified by a real-time messaging fabric, without vendor lock-in.
          </p>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Product</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in productLinks" :key="`product-${index}`">
              <a
                :href="link.href"
                class="text-gray-300 hover:text-white transition-colors block py-1"
              >
                {{ link.text }}
              </a>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Built On</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in builtOnLinks" :key="`builton-${index}`">
              <a
                :href="link.href"
                class="text-gray-300 hover:text-white transition-colors block py-1"
              >
                {{ link.text }}
              </a>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Resources</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in resourceLinks" :key="`resource-${index}`">
              <a
                :href="link.href"
                class="text-gray-300 hover:text-white transition-colors block py-1"
              >
                {{ link.text }}
              </a>
            </li>
          </ul>
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-4">Contact</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in contactLinks" :key="`contact-${index}`">
              <a
                :href="link.href"
                class="text-gray-300 hover:text-white transition-colors block py-1"
              >
                {{ link.text }}
              </a>
            </li>
          </ul>
        </div>
      </div>
      <div class="mt-10 sm:mt-12 pt-6 sm:pt-8 border-t border-gray-700 text-center text-gray-400">
        <p>&copy; {{ new Date().getFullYear() }} Stone-Age.io. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import HomeLink from '../common/HomeLink.vue';

/**
 * Footer — updated links to match new page sections
 */

const productLinks = [
  { text: 'For Integrators', href: '/for-integrators' },
  { text: 'For IT Teams', href: '/for-it-teams' },
  // "Pricing", not "Get started", even though that is the section's heading
  // now. This is the one place a reader scans for the literal word, and the
  // section leads with the price, so the link keeps its promise.
  { text: 'Pricing', href: '/#pricing' },
  { text: 'Platform', href: '/#platform-tour' },
  { text: 'What It Is', href: '/#what-it-is' }
];

const builtOnLinks = [
  { text: 'Built on Stone-Age', href: '/built-on' },
  { text: 'Rule-Router', href: '/rule-router' },
  { text: 'Agent', href: '/agent' },
  { text: 'stone CLI', href: '/stone-cli' },
  { text: 'Services', href: '/services' },
  { text: 'Firmware', href: '/firmware' },
  { text: 'Access Control', href: '/access-control' },
  { text: 'Kiosk', href: '/kiosk' },
  { text: 'Helpdesk', href: '/helpdesk' }
];

const resourceLinks = [
  { text: 'GitHub', href: 'https://github.com/stone-age-io/' },
  { text: 'Documentation', href: 'https://docs.stone-age.io' }
];

const contactLinks = [
  { text: 'Contact Us', href: 'mailto:info@stone-age.io' },
  { text: 'Support', href: 'mailto:info@stone-age.io' }
];
</script>
