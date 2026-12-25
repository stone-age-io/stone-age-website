<template>
  <ProjectPage :project="project" />
</template>

<script setup>
/**
 * Kiosk project page — application built on Stone-Age.
 */
import ProjectPage from '../../components/builton/ProjectPage.vue';

const project = {
  kind: 'Reference application',
  name: 'Kiosk',
  tagline: 'Self-service checkout for tool cribs and storerooms. Scan a badge, scan items, walk away.',
  github: 'https://github.com/stone-age-io/kiosk',
  docs: 'https://docs.stone-age.io/doc/kiosk',
  description: [
    'A self-service checkout kiosk for tool cribs and consumable storerooms. One Go binary, under 40 MB, embeds PocketBase, SQLite, and a touch-friendly Vue UI, so deployment is copying a file to the edge box. Workers identify by badge scan and never sign in at the kiosk.',
    'Two optional binaries share its code: a central controller that combines a fleet of kiosks into one ledger, and a timeclock page where workers clock in and out from their phones.',
  ],
  image: {
    src: '/images/builton/kiosk.webp',
    alt: 'The checkout screen: a saw to check out, a socket set to return and batteries to consume, in one cart',
    width: 1920,
    height: 1200,
    caption: 'One cart with a checkout, a return and a consumable, with demo data.',
  },
  features: [
    {
      icon: 'pi-id-card',
      color: '#3b82f6',
      title: 'Badge-scan checkout',
      text: 'The kiosk box is the trust boundary: scan a badge, scan items, confirm. Serialized tools and quantity-tracked consumables in the same flow.',
    },
    {
      icon: 'pi-clock',
      color: '#f59e0b',
      title: 'Timeclock',
      text: 'Workers punch in and out at the kiosk or from their phones. Optional interlocks: require clock-in before checkout, block clock-out with tools still open.',
    },
    {
      icon: 'pi-wifi',
      color: '#ec4899',
      title: 'Offline-first',
      text: 'The local database is authoritative. If NATS goes down, the kiosk keeps checking out and sends its events when the connection returns. After a long outage or a restart, an admin can send the history again.',
    },
    {
      icon: 'pi-wrench',
      color: '#6366f1',
      title: 'Instance lifecycle',
      text: 'Serialized units carry a barcode and, if you use RFID, a tag, with per-unit maintenance and retirement states. An optional RFID reader can scan a counter, or compare a cabinet with what should be in it.',
    },
  ],
  stoneAge: {
    title: 'How it uses Stone-Age',
    points: [
      'Each kiosk sends its events to the controller over JetStream, and a repeated delivery changes nothing.',
      'Catalog changes go down to each kiosk through NATS KV.',
      'Admins can adjust stock or close a checkout on any kiosk from the controller, over NATS request/reply.',
    ],
  },
};
</script>
