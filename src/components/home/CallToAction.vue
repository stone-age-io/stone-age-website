<template>
  <section id="pricing" class="py-16 md:py-24 dark-section" :style="{ backgroundColor: 'var(--color-primary)' }">
    <div class="container text-center">
      <h2 class="text-3xl md:text-4xl font-bold mb-6 text-white">Get started</h2>
      <p class="text-lg sm:text-xl mb-12 max-w-2xl mx-auto text-white">
        Predictable pricing per site, with room to grow. No per-door or per-device fees, and no
        surcharge for the vendor clouds you connect.
      </p>

      <!-- Pricing cards grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 max-w-5xl mx-auto">
        <PricingCard
          v-for="(plan, index) in pricingPlans"
          :key="`plan-${index}`"
          :name="plan.name"
          :subtitle="plan.subtitle"
          :price="plan.price"
          :features="plan.features"
          :cta-text="plan.ctaText"
          :cta-link="plan.ctaLink"
          :cta-class="plan.ctaClass"
          :header-bg-color="plan.headerBgColor"
          :subtitle-class="plan.subtitleClass"
        />
      </div>

      <p class="text-sm leading-relaxed mt-8 max-w-2xl mx-auto text-white/90">
        A site is a place where equipment connects to the platform directly. Anything that arrives
        through a vendor's cloud counts as part of that cloud, not as a site. On Dedicated, every
        organization counts as at least one site.
      </p>

      <p class="text-sm leading-relaxed mt-4 max-w-2xl mx-auto text-white/90">
        Hosted and Dedicated plans include connection and message storage headroom sized for
        typical commercial and industrial facilities. High-frequency streaming, extended
        historical retention, or enterprise-scale workloads move to dedicated capacity.
      </p>

      <p class="text-sm leading-relaxed mt-4 max-w-2xl mx-auto text-white/90">
        Plans cover the platform and its components. The access control, kiosk and helpdesk
        reference applications are open source and yours to run, but they are not part of a plan.
      </p>

      <!-- Secondary actions -->
      <div class="flex flex-col sm:flex-row justify-center gap-4 mt-10">
        <a v-for="(button, index) in actionButtons" :key="`action-btn-${index}`"
           :href="button.href"
           class="inline-flex items-center justify-center px-5 py-3 rounded-md font-medium transition-all"
           :class="button.classes"
           :target="button.external ? '_blank' : '_self'"
           :rel="button.external ? 'noopener noreferrer' : ''">
          <i :class="`pi ${button.icon} mr-2`"></i>
          {{ button.text }}
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import PricingCard from '../pricing/PricingCard.vue';

/**
 * Pricing section, headed "Get started". The anchor stays `pricing`: /#pricing
 * links and the footer's "Pricing" entry land here.
 *
 * Prices also appear in ForItTeamsView (Hosted) and ForIntegratorsView
 * (Dedicated). Change them together.
 *
 * Terms used on the page:
 *   - Site is the only meter, on every plan. The definition under the cards
 *     says what counts as one. Do not say "location": a Location is a record in
 *     the console and can be a single room.
 *   - "Customer" means the integrator's customer, and only the Dedicated card
 *     uses it.
 *   - Capacity is fair use, never unlimited. The second note under the cards
 *     says what happens past it.
 *   - The Self-hosted card promises community support only. Do not add a
 *     response time here that SECURITY.md in the platform repository does not
 *     also commit to.
 */

const pricingPlans = [
  {
    name: 'Hosted account',
    subtitle: 'For end users',
    headerBgColor: '#1F2733',
    subtitleClass: 'text-gray-300',
    price: '$149<span class="text-base font-normal">/mo</span>',
    features: [
      'The full platform: console, dashboards, automation, and device agent',
      'Up to 3 sites included, $49/mo per additional site',
      'No per-door or per-device licensing; generous fair-use capacity included',
      'Event retention and digital twin state; capacity expands as you grow',
      'Remote support and configuration changes included; on-site work quoted'
    ],
    ctaText: 'Get demo access',
    ctaLink: 'mailto:info@stone-age.io?subject=Demo%20access',
    ctaClass: 'border border-gray-500 bg-gray-700 hover:bg-gray-600 text-white'
  },
  {
    name: 'Dedicated',
    subtitle: 'For integrators and MSPs',
    headerBgColor: '#0D9488', // platform accent
    subtitleClass: 'text-teal-100',
    price: '$499<span class="text-base font-normal">/mo</span>',
    features: [
      'Your own instance, your brand, your domains',
      'Your own signing keys, database, and encryption key',
      'Includes 10 sites across all organizations, $29/mo per additional site',
      'Unlimited organizations for your customers, priced by site, not by org',
      'Each customer in its own NATS account and Nebula CA'
    ],
    ctaText: 'For integrators',
    ctaLink: '/for-integrators',
    ctaClass: 'bg-white hover:bg-gray-100 text-teal-700'
  },
  {
    name: 'Self-hosted',
    subtitle: 'Open source',
    headerBgColor: '#1F2733',
    subtitleClass: 'text-gray-300',
    price: 'Free',
    features: [
      'The same binaries we run, under an open-source licence',
      'Nothing held back: no open-core edition, no feature gates',
      'You run the control plane, hold the keys, and own the backups',
      'Community support through GitHub issues; paid support by arrangement'
    ],
    ctaText: 'View on GitHub',
    ctaLink: 'https://github.com/stone-age-io/platform',
    ctaClass: 'border border-gray-500 bg-gray-700 hover:bg-gray-600 text-white'
  }
];

const actionButtons = [
  {
    text: 'Read Documentation',
    icon: 'pi-file',
    href: 'https://docs.stone-age.io',
    classes: 'bg-transparent border border-white text-white hover:bg-white/10',
    external: true
  },
  {
    text: 'Contact Us',
    icon: 'pi-envelope',
    href: 'mailto:info@stone-age.io',
    classes: 'bg-transparent border border-white text-white hover:bg-white/10',
    external: false
  }
];
</script>
