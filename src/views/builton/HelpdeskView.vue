<template>
  <ProjectPage :project="project" />
</template>

<script setup>
/**
 * Helpdesk project page — application built on Stone-Age.
 */
import ProjectPage from '../../components/builton/ProjectPage.vue';

const project = {
  kind: 'Reference application',
  name: 'Helpdesk',
  tagline: 'A service desk for people who run other people’s infrastructure: reactive support tickets and proactive field work in one binary.',
  github: 'https://github.com/stone-age-io/helpdesk',
  docs: 'https://docs.stone-age.io/doc/helpdesk',
  description: [
    'A service desk for MSPs and platform operators. It handles reactive support tickets and the proactive side of running infrastructure: projects, installations, and on-site field work. One Go binary embeds PocketBase and a Vue SPA with two front doors, a staff app for agents and a self-service portal for requesters, so deployment is copying a file to the box.',
    'The signature feature is machine-generated tickets. Customer devices and automation publish over NATS and tickets appear with unforgeable, subject-based provenance; humans file through the portal, the staff app, or an authenticated webhook. Every on-site visit, logged hour, and project rolls up to the ticket, which stays the canonical ledger.',
  ],
  image: {
    src: '/images/builton/helpdesk.webp',
    srcDark: '/images/builton/helpdesk-dark.webp',
    alt: 'A ticket filed by a plant controller, with logged work, an internal note and replies',
    width: 1920,
    height: 1200,
    caption: 'A ticket that a pump controller filed over NATS, with demo data.',
  },
  features: [
    {
      icon: 'pi-bolt',
      color: '#14b8a6',
      title: 'Machine-generated tickets',
      text: 'Devices publish to NATS and tickets appear automatically. The customer org is parsed from the operator-signed subject, so provenance is unforgeable and redelivery is a harmless no-op.',
    },
    {
      icon: 'pi-users',
      color: '#3b82f6',
      title: 'Two front doors',
      text: 'One binary serves a staff app for agents and a customer-scoped requester portal. Collection rules keep each requester to their own org’s tickets and hide internal comments and the MSP roster.',
    },
    {
      icon: 'pi-map-marker',
      color: '#f59e0b',
      title: 'Visits and lite dispatch',
      text: 'Promote any ticket to on-site work: schedule a tech, work from a mobile view with Arrive, timer and Complete steps, and track a trustworthy who-went-when history without touching the ticket schema.',
    },
    {
      icon: 'pi-clock',
      color: '#8b5cf6',
      title: 'Time tracking',
      text: 'Agents log minutes by hand or run a start/stop timer that resolves into the ticket’s time ledger. Totals are exposed per customer only when the MSP opts to show them.',
    },
  ],
  stoneAge: {
    title: 'How it uses Stone-Age',
    points: [
      'Tickets from devices arrive over JetStream, with the customer read from the operator-signed subject.',
      'Each ticket change can go back out as an event, so your own automation can react to it.',
      'Requesters see only their own company. The server enforces that on every request.',
    ],
  },
};
</script>
