<template>
  <ProjectPage :project="project" />
</template>

<script setup>
/**
 * Services project page — component of the Stone-Age stack.
 *
 * Copy follows the services repository's README, watchdog.md, history.md and
 * creds-keeper.md. Keep claims to shipped behavior: one instance per
 * organization account, environment variables only, no HA for the watchdog.
 */
import ProjectPage from '../../components/builton/ProjectPage.vue';

const project = {
  kind: 'Component',
  name: 'Services',
  tagline: 'Small NATS services that run in each organization’s account: notice silence, keep history, and keep credentials current.',
  github: 'https://github.com/stone-age-io/services',
  docs: 'https://docs.stone-age.io/doc/services',
  description: [
    'Rule-router reacts to each message as it arrives, and it is stateless by design. Some jobs need state over time instead: noticing that a message stopped arriving, or keeping months of readings. The services cover those jobs. Each one runs inside one organization’s NATS account, with its own Thing and its own credential, so it reaches nothing outside that customer.',
    'They are all built the same way: one static binary and one container image per service, configured by environment variables only, discoverable as a NATS micro service, and reporting on the same /api/ready and /metrics endpoints as the rest of the platform.',
  ],
  features: [
    {
      icon: 'pi-bell',
      color: '#ef4444',
      title: 'Watchdog',
      text: 'Reports when targets stop sending messages: a gateway goes quiet, a sensor dies, a site loses its uplink. Silence produces no message, so the watchdog remembers what it expects and writes up and down changes to KV for the console and your rules.',
    },
    {
      icon: 'pi-history',
      color: '#3b82f6',
      title: 'History',
      text: 'Keeps an organization’s telemetry, events and twin values for months, in its own VictoriaMetrics and VictoriaLogs on hosts you run. Grafana or Perses reads them, and the console queries them over NATS.',
    },
    {
      icon: 'pi-map-marker',
      color: '#10b981',
      title: 'Readings grouped by place',
      text: 'History also serves the organization’s inventory to VictoriaMetrics, so a dashboard can group readings by site or building without that information baked into every message.',
    },
    {
      icon: 'pi-key',
      color: '#f59e0b',
      title: 'creds-keeper',
      text: 'Keeps a credential file current for a program that is not ours, such as Telegraf, rule-router or eKuiper. When you regenerate or revoke that program’s credential in the console, the change reaches the running process.',
    },
    {
      icon: 'pi-replay',
      color: '#8b5cf6',
      title: 'Nothing lost during an outage',
      text: 'History acknowledges a message only once its store has accepted it. While a database is down, the stream holds everything and delivers it again when the store returns.',
    },
    {
      icon: 'pi-box',
      color: '#6366f1',
      title: 'One command to onboard',
      text: 'Each organization takes the services’ Thing Types and NATS roles from one contract folder, applied with stone apply --template. The roles grant only what each service needs, and integration tests check them.',
    },
  ],
  stoneAge: {
    title: 'Role in the stack',
    points: [
      'The watchdog covers the one thing rules cannot see: a message that never arrives.',
      'History is Layer 3 of the platform, the memory. It reads the streams the earlier layers already publish, so adding it rewrites nothing.',
      'One instance of each per organization, signed in as its own Thing, so a customer’s services are isolated the same way the customer is.',
      'Optional. Run them when a question needs them, and keep using Telegraf or your own consumers if you prefer.',
    ],
  },
};
</script>
