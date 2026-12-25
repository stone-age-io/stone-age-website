<template>
  <ProjectPage :project="project" />
</template>

<script setup>
/**
 * Rule-Router project page — component of the Stone-Age stack.
 */
import ProjectPage from '../../components/builton/ProjectPage.vue';

const project = {
  kind: 'Component',
  name: 'Rule-Router',
  tagline: 'A NATS-native rule engine. Router, HTTP gateway, and cron scheduler in one binary, with one YAML syntax.',
  github: 'https://github.com/skeeeon/rule-router',
  docs: 'https://docs.stone-age.io/doc/rule-router',
  description: [
    'The automation layer of the Stone-Age stack: a stateless-per-message rule engine that evaluates events in microseconds. Rules are declarative YAML with a single trigger-condition-action shape, whether the trigger is a NATS subject, an inbound webhook, or a cron schedule.',
    'Durable state is kept in NATS KV, so rules can deduplicate alarms, track presence, and rate-limit actions, and you can restart the engine or run several copies of it. Rules load from files or a NATS KV bucket, and a change is picked up without a restart.',
  ],
  image: {
    src: '/images/builton/rule-router.webp',
    srcDark: '/images/builton/rule-router-dark.webp',
    alt: 'The Rule Builder: rule files on the left, the YAML editor in the middle and a live test on the right',
    width: 1920,
    height: 1200,
    caption: 'The Rule Builder web UI. Its checks and tests run the real rule engine in the browser.',
  },
  features: [
    {
      icon: 'pi-share-alt',
      color: '#8b5cf6',
      title: 'Router',
      text: 'NATS-to-NATS rules with rich conditions, template substitution, KV lookups, and fan-out over lists, evaluated in microseconds.',
    },
    {
      icon: 'pi-globe',
      color: '#3b82f6',
      title: 'HTTP gateway',
      text: 'Inbound webhooks (with HMAC verification) become NATS messages; outbound actions call HTTP APIs with retry and exponential backoff.',
    },
    {
      icon: 'pi-calendar',
      color: '#f59e0b',
      title: 'Scheduler',
      text: 'Cron-driven publishes with timezone support, including KV-driven fan-out: one schedule, an action per device on the list.',
    },
    {
      icon: 'pi-database',
      color: '#10b981',
      title: 'KV-backed state',
      text: 'Alarm dedup, presence tracking, and rate limiting via NATS KV: durable, shared across instances, and inspectable with standard tools.',
    },
  ],
  codeExample: {
    title: 'One rule, start to finish',
    code: `- trigger:
    subject: sensors.*.temperature
  conditions:
    operator: and
    items:
      - field: "{value}"
        operator: gt
        value: "{@kv.sensor_config.{@subject.1}:max_temp}"
  action:
    subject: alerts.{@subject.1}.overtemp
    payload: |
      {
        "sensor": "{@subject.1}",
        "reading": {value},
        "at": "{@timestamp()}"
      }`,
  },
  stoneAge: {
    title: 'Role in the stack',
    points: [
      'Layer 1 of the platform: reflexes. It reacts to events in real time so nothing upstream has to poll.',
      'Deploys next to a NATS leaf node at the edge, so alerts keep firing with zero cloud dependency.',
      'Consumes the same subjects, KV buckets, and JetStream streams the platform provisions.',
      'Predates the platform and stands alone: any NATS deployment can use it, with or without Stone-Age.',
    ],
  },
};
</script>
