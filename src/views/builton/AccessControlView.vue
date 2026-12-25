<template>
  <ProjectPage :project="project" />
</template>

<script setup>
/**
 * Access Control project page — application built on Stone-Age.
 */
import ProjectPage from '../../components/builton/ProjectPage.vue';

const project = {
  kind: 'Reference application',
  name: 'Access Control',
  tagline: 'Badge-in access control where every door keeps deciding locally, even when the internet dies.',
  github: 'https://github.com/stone-age-io/access-control',
  docs: 'https://docs.stone-age.io/doc/access-control',
  description: [
    'A NATS-native physical access control system. A central control plane is the system of record for cardholders, roles, access groups, schedules, and doors. Policy is mirrored to NATS KV, and edge controllers make every grant/deny decision locally with a pure, table-tested function. No network round-trip per badge tap.',
    'Controllers drive real hardware: OSDP badge readers over RS485, relay-driven locks and door inputs via GPIO or I2C expanders. Every event, from badge taps to door alarms, flows back through JetStream into a complete, rebuildable audit trail.',
  ],
  image: {
    src: '/images/builton/access-control.webp',
    srcDark: '/images/builton/access-control-dark.webp',
    alt: 'The Alarm Console: one forced door and two doors held open, each with an Ack button',
    width: 1920,
    height: 960,
    caption: 'The Alarm Console, with demo data.',
  },
  features: [
    {
      icon: 'pi-bolt',
      color: '#f59e0b',
      title: 'Edge-autonomous decisions',
      text: 'The grant/deny decision is a pure function over in-memory policy. Doors keep working when the internet is down, and controllers converge automatically on reconnect.',
    },
    {
      icon: 'pi-microchip',
      color: '#3b82f6',
      title: 'Real hardware drivers',
      text: 'OSDP readers over RS485, GPIO relays and door inputs (Linux char device), MCP23017 I2C expanders. Simulated drivers for development without hardware.',
    },
    {
      icon: 'pi-history',
      color: '#8b5cf6',
      title: 'Complete audit trail',
      text: 'Every tap and door event lands in JetStream, the system of record, and is projected into the UI as a searchable, rebuildable timeline.',
    },
    {
      icon: 'pi-shield',
      color: '#10b981',
      title: 'Intrusion-lite',
      text: 'Area arm states, forced-door and held-open alarms, entry-disarm on valid badge, and opt-in email notifications for alarm events.',
    },
  ],
  stoneAge: {
    title: 'How it uses Stone-Age',
    points: [
      'Policy is mirrored into NATS KV. Each controller watches it, and decides from its own copy.',
      'JetStream is the durable event ledger behind the audit trail and the notifications.',
      'Subjects and heartbeats follow the same conventions as every other device on the platform.',
    ],
  },
};
</script>
