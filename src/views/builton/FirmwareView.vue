<template>
  <ProjectPage :project="project" />
</template>

<script setup>
/**
 * Firmware project page — stone-esp32, its ESPHome component, and nats-esp32.
 *
 * Copy follows the stone-esp32 README, docs/esphome.md and the nats-esp32
 * README. Keep claims to shipped behavior: ESP32 with ESP-IDF only (no
 * Arduino), and the prefix and servers still come from the device's own
 * settings even when the credential comes from the platform.
 */
import ProjectPage from '../../components/builton/ProjectPage.vue';

const project = {
  kind: 'Component',
  name: 'Firmware',
  tagline: 'An ESP32 as a first-class device on the platform, with no agent or gateway in front of it. In C++, or in ESPHome YAML.',
  github: 'https://github.com/stone-age-io/stone-esp32',
  docs: 'https://docs.stone-age.io/doc/firmware',
  description: [
    'A microcontroller can be a Thing in its own right: its own identity, its own credential, and its own place in the subject namespace. stone-esp32 gives an ESP32 the same conventions the edge agent uses: events under its subject prefix, reported and desired state in the digital twin, and commands and health as a NATS micro service. It reproduces those conventions and invents none.',
    'For a device whose sensors ESPHome already reads, the ESPHome component puts the same library behind a few lines of YAML. Underneath both is nats-esp32, our general-purpose NATS client for ESP-IDF, tested against a real nats-server on an emulated ESP32 on every push.',
  ],
  features: [
    {
      icon: 'pi-id-card',
      color: '#3b82f6',
      title: 'Its own identity',
      text: 'The device connects with its own Thing’s credential and publishes under its own subjects. Revoke it in the console and that one device is out, with nothing shared to rotate.',
    },
    {
      icon: 'pi-sync',
      color: '#10b981',
      title: 'The digital twin',
      text: 'Report state into the twin, and receive desired values such as a setpoint from people and rules at the hub. The device decides what to apply and echoes what it did.',
    },
    {
      icon: 'pi-cog',
      color: '#8b5cf6',
      title: 'Commands and health',
      text: 'Commands and a health check answer as a NATS micro service, the same way the edge agent does, so the tools that find and query agents find these devices too.',
    },
    {
      icon: 'pi-file-edit',
      color: '#f59e0b',
      title: 'ESPHome in YAML',
      text: 'Add the component to an ESPHome device and its sensors report to the platform through actions, lambdas and triggers you already know. It builds alongside ESPHome’s encrypted API.',
    },
    {
      icon: 'pi-cloud-download',
      color: '#ec4899',
      title: 'Credentials from the platform',
      text: 'A device can sign in to the platform as its Thing and fetch its own credential, or make its own key and enroll only the public half, so the private key never leaves the chip.',
    },
    {
      icon: 'pi-check-circle',
      color: '#6366f1',
      title: 'Test status for every feature',
      text: 'Every client feature is marked tested, unit tested or unverified, and each release is checked by hand on real boards. You know what has been proven before you ship it.',
    },
  ],
  codeExample: {
    title: 'An ESPHome device, on the platform',
    code: `external_components:
  - source: github://stone-age-io/stone-esp32@v0.3.0

esp32:
  board: esp32dev
  framework:
    type: esp-idf

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

stone_esp32:
  id: stone
  code: S01
  prefix: sensor.S01
  servers: tls://nats.example.com:4222
  creds: !secret stone_creds`,
  },
  stoneAge: {
    title: 'Role in the stack',
    points: [
      'The edge of the inventory: a sensor or controller becomes a Thing that the console, rules and dashboards see like any other device.',
      'Connects directly to the hub or to a site’s leaf node, so a site keeps working through a WAN outage.',
      'Uses the same subjects, twin buckets and micro service conventions as the agent, so nothing upstream needs to know which one it is talking to.',
      'ESP32 with ESP-IDF only. For a Linux box, a Windows server or a gateway, use the agent.',
    ],
  },
};
</script>
