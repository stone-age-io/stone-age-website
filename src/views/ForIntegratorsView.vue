<template>
  <div>
    <!-- Hero -->
    <section class="py-16 sm:py-20 md:py-24" :style="{ backgroundColor: 'var(--color-background-alt)' }">
      <div class="container">
        <div class="max-w-3xl">
          <p class="text-sm font-semibold uppercase tracking-wide mb-4" :style="{ color: 'var(--color-primary)' }">
            For integrators and MSPs
          </p>
          <h1 class="text-3xl sm:text-4xl md:text-5xl font-bold mb-6" :style="{ color: 'var(--color-content-primary)' }">
            The platform you'd otherwise have to build yourself.
          </h1>
          <p class="text-lg sm:text-xl leading-relaxed mb-8" :style="{ color: 'var(--color-content-secondary)' }">
            When you run equipment for many customers, keeping them apart has to work in the message
            broker, the network, and the inventory at the same time. Here, adding a customer sets up
            all three in one step, on hardware you control and under your brand. You keep the customer
            relationship and the recurring revenue.
          </p>
          <div class="flex flex-col sm:flex-row gap-4">
            <a
              href="mailto:info@stone-age.io?subject=Demo%20access%20for%20integrators"
              class="btn btn-primary inline-flex items-center justify-center px-6 py-3 rounded-md font-medium"
            >Get demo access</a>
            <a
              href="https://github.com/stone-age-io"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center px-6 py-3 rounded-md font-medium border"
              :style="{ borderColor: 'var(--color-primary)', color: 'var(--color-primary)' }"
            >Read the source</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Isolation -->
    <section class="section" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl mb-8">
          <h2 class="text-2xl sm:text-3xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            The message broker and the network keep your customers separate
          </h2>
          <p class="leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
            Each customer organization gets its own NATS account and its own Nebula certificate
            authority. The NATS server keeps accounts apart, and a Nebula host trusts only certificates
            from its own organization's authority. Accounts start isolated, so a compromised device in one
            customer's building has no path into another's unless you create one. Where you do want traffic
            to cross, you add an export and a matching import. For example, a managed organization exports its
            application events into your own account, under a prefix that carries the customer's identity
            from a signed token.
          </p>
          <p class="leading-relaxed mt-4" :style="{ color: 'var(--color-content-secondary)' }">
            The console works differently. All the customers on an instance share one database, which holds
            their inventory and issued credentials, and access rules that we test on every release keep them
            apart. A dedicated instance has its own signing keys, database and encryption key, so the only
            customers in that database are yours.
          </p>
        </div>

        <!--
          Tenancy diagram: the two per-customer boundaries by name, and the path between
          customers struck out.

          The strike means "not by default", not "impossible": accounts start isolated,
          and traffic crosses only where an export and a matching import exist. Do not
          restore an absolute label here. Managed organizations use exactly that
          mechanism to export their app events into the operator hub account, so an
          absolute claim would contradict how Helpdesk receives tickets.
        -->
        <div class="dg-scroll mb-10">
          <svg
            class="dg"
            viewBox="0 0 720 234"
            role="img"
            aria-label="Your dedicated instance holds each customer in its own organization, with its own NATS account and its own Nebula certificate authority. No path exists between two customers unless you grant one."
          >
            <rect x="2" y="2" width="716" height="228" rx="10" class="dg-box-instance" stroke-width="1.5" />
            <text x="20" y="28" class="dg-title">Your dedicated instance</text>
            <text x="20" y="46" class="dg-sub">your signing keys, your database, your encryption key</text>

            <!-- Customer A -->
            <rect x="20" y="62" width="210" height="96" rx="8" class="dg-box-org" stroke-width="1.5" />
            <text x="36" y="88" class="dg-title">Customer A</text>
            <circle cx="42" cy="110" r="4" class="dg-dot-nats" />
            <text x="54" y="114" class="dg-sub">own NATS account</text>
            <circle cx="42" cy="134" r="4" class="dg-dot-nebula" />
            <text x="54" y="138" class="dg-sub">own Nebula CA</text>

            <!-- Customer B -->
            <rect x="255" y="62" width="210" height="96" rx="8" class="dg-box-org" stroke-width="1.5" />
            <text x="271" y="88" class="dg-title">Customer B</text>
            <circle cx="277" cy="110" r="4" class="dg-dot-nats" />
            <text x="289" y="114" class="dg-sub">own NATS account</text>
            <circle cx="277" cy="134" r="4" class="dg-dot-nebula" />
            <text x="289" y="138" class="dg-sub">own Nebula CA</text>

            <!-- Customer C -->
            <rect x="490" y="62" width="210" height="96" rx="8" class="dg-box-org" stroke-width="1.5" />
            <text x="506" y="88" class="dg-title">Customer C</text>
            <circle cx="512" cy="110" r="4" class="dg-dot-nats" />
            <text x="524" y="114" class="dg-sub">own NATS account</text>
            <circle cx="512" cy="134" r="4" class="dg-dot-nebula" />
            <text x="524" y="138" class="dg-sub">own Nebula CA</text>

            <!-- The path a reader assumes exists -->
            <path d="M 125 158 V 192 H 360 V 158" class="dg-blocked" />
            <circle cx="242" cy="192" r="11" class="dg-x-bg" />
            <line x1="235" y1="185" x2="249" y2="199" class="dg-x" />
            <line x1="249" y1="185" x2="235" y2="199" class="dg-x" />
            <text x="242" y="218" text-anchor="middle" class="dg-note">no path unless you grant one</text>

            <text x="700" y="218" text-anchor="end" class="dg-sub">one account and one CA per customer, however many you add</text>
          </svg>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div v-for="(item, index) in isolationPoints" :key="`iso-${index}`">
            <h3 class="font-semibold mb-2" :style="{ color: 'var(--color-content-primary)' }">
              {{ item.title }}
            </h3>
            <p class="text-sm leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
              {{ item.body }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!--
      Scoped to what the gateway and the bus actually do: webhook in, API call out,
      cron poll, native MQTT. It does not claim we administer another vendor's panel
      or take over its authorization, because we do not.
    -->
    <section class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl mb-8">
          <h2 class="text-2xl sm:text-3xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            Start with the customers you already have
          </h2>
          <p class="leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
            The automation layer speaks HTTP in both directions and MQTT natively, so systems already
            running in a customer's buildings, and the cloud platforms beside them, can put their events on
            the bus without new hardware. You can automate across their sites first and replace hardware
            later, one device at a time.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div
            v-for="(item, index) in bridgingPoints"
            :key="`bridge-${index}`"
            class="p-5 rounded-lg"
            :style="{ backgroundColor: 'var(--color-background-alt)', border: '1px solid var(--color-border)' }"
          >
            <h3 class="font-semibold mb-2" :style="{ color: 'var(--color-content-primary)' }">
              {{ item.title }}
            </h3>
            <p class="text-sm leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
              {{ item.body }}
            </p>
          </div>
        </div>

        <p class="max-w-3xl mt-6 leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
          Where you do install new hardware, the open-source access control reference application shows
          the same stack driving OSDP readers and GPIO or I2C lock hardware directly, so a retrofit and a
          new build can share one bus.
        </p>
      </div>
    </section>

    <!-- The two structural arguments -->
    <section class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div
            v-for="(item, index) in structuralArguments"
            :key="`arg-${index}`"
            class="p-6 rounded-lg border"
            :style="{ borderColor: 'var(--color-border)', backgroundColor: 'var(--color-background-alt)' }"
          >
            <h2 class="text-xl sm:text-2xl font-bold mb-3" :style="{ color: 'var(--color-content-primary)' }">
              {{ item.title }}
            </h2>
            <p class="leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
              {{ item.body }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Config in version control -->
    <section class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl mb-8">
          <h2 class="text-2xl sm:text-3xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            Site config lives in version control
          </h2>
          <p class="leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
            Configuring fifty sites by hand is slow, and it leaves no record of who changed what. The
            <code class="font-mono text-sm">stone</code> CLI pulls every tenant resource into a directory
            of YAML, so you can review a site's configuration in git and set up the next site the same way.
          </p>
        </div>

        <div
          class="rounded-lg p-5 overflow-x-auto mb-6"
          :style="{ backgroundColor: 'var(--color-background-alt)', border: '1px solid var(--color-border)' }"
        >
          <pre class="font-mono text-xs sm:text-sm leading-relaxed" :style="{ color: 'var(--color-content-primary)' }"><code>stone pull --workspace . --set-workspace   # every thing, location, type as YAML
git diff                                   # review the change like any other code
stone apply                                # creates and updates, never deletes</code></pre>
        </div>

        <ul class="space-y-3 max-w-3xl">
          <li v-for="(point, index) in iacPoints" :key="`iac-${index}`" class="flex items-start">
            <span class="mr-3 mt-1 flex-shrink-0" :style="{ color: 'var(--color-primary)' }">&#10003;</span>
            <span :style="{ color: 'var(--color-content-secondary)' }">{{ point }}</span>
          </li>
        </ul>
      </div>
    </section>

    <!-- Assistants, boundary first -->
    <section class="section" :style="{ backgroundColor: 'var(--color-background-alt)' }">
      <div class="container">
        <div class="max-w-3xl mb-8">
          <h2 class="text-2xl sm:text-3xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            Use an AI assistant with the model you choose
          </h2>
          <p class="leading-relaxed mb-4" :style="{ color: 'var(--color-content-secondary)' }">
            The CLI ships with a reference that AI assistants can read, so an assistant can draft a site's
            configuration for you. You can check each of these limits on its access yourself.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
          <div
            v-for="(guard, index) in guardrails"
            :key="`guard-${index}`"
            class="p-5 rounded-lg"
            :class="guard.span ? 'md:col-span-2' : ''"
            :style="{ backgroundColor: 'var(--color-background)', border: '1px solid var(--color-border)' }"
          >
            <h3 class="font-semibold mb-2" :style="{ color: 'var(--color-content-primary)' }">
              {{ guard.title }}
            </h3>
            <p class="text-sm leading-relaxed max-w-3xl" :style="{ color: 'var(--color-content-secondary)' }">
              {{ guard.body }}
            </p>
          </div>
        </div>

        <p class="max-w-3xl leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
          You can use an assistant that routes through OpenRouter, or run a model inside your own network.
        </p>
      </div>
    </section>

    <!-- What it costs and what you keep -->
    <section class="section" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl mb-8">
          <h2 class="text-2xl sm:text-3xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            Pricing for a dedicated instance
          </h2>
          <p class="leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
            A dedicated instance is <strong>$499/month and includes ten sites</strong> across all your
            customer organizations. Each site after that is <strong>$29/month</strong>. Organizations are
            unlimited, and each counts as at least one site. What you charge your customers, and how,
            is yours to decide. Here is what you pay us at typical fleet sizes.
          </p>
        </div>

        <div class="max-w-3xl overflow-x-auto rounded-lg" :style="{ border: '1px solid var(--color-border)' }">
          <table class="w-full text-sm">
            <thead>
              <tr :style="{ backgroundColor: 'var(--color-background-alt)' }">
                <th class="text-left font-semibold px-4 py-3" :style="{ color: 'var(--color-content-primary)' }">
                  Customer orgs
                </th>
                <th
                  v-for="sites in fleetSiteAverages"
                  :key="`fh-${sites}`"
                  class="text-left font-semibold px-4 py-3"
                  :style="{ color: 'var(--color-content-primary)' }"
                >Avg {{ sites }} sites each</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="orgs in fleetOrgCounts"
                :key="`fr-${orgs}`"
                :style="{ borderTop: '1px solid var(--color-border)' }"
              >
                <td class="px-4 py-3" :style="{ color: 'var(--color-content-secondary)' }">{{ orgs }}</td>
                <td
                  v-for="sites in fleetSiteAverages"
                  :key="`fc-${orgs}-${sites}`"
                  class="px-4 py-3"
                >
                  <div class="font-semibold" :style="{ color: 'var(--color-content-primary)' }">
                    {{ money(dedicatedMonthly(orgs * sites)) }}/mo
                  </div>
                  <div class="text-xs mt-0.5" :style="{ color: 'var(--color-content-secondary)' }">
                    {{ money(Math.round(dedicatedMonthly(orgs * sites) / orgs)) }} per customer
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="max-w-3xl mt-6 leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
          Past the included sites your cost settles near $30 a site, with no per-device or per-door fees.
          If a customer grows into high-volume streaming or long retention, we size the extra capacity and
          quote it before it's added, so you can price it into that customer's contract.
        </p>
      </div>
    </section>

    <!--
      Who is behind it. The one-maintainer sentence matches SECURITY.md in the
      platform repository; change them together. Promise no response time or
      handover here that is not written down somewhere a customer can hold us to.
    -->
    <section class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div class="max-w-3xl">
          <h2 class="text-2xl sm:text-3xl font-bold mb-4" :style="{ color: 'var(--color-content-primary)' }">
            Built by an integrator
          </h2>
          <p class="leading-relaxed mb-4" :style="{ color: 'var(--color-content-secondary)' }">
            Stone-Age comes from
            <a
              href="https://www.816tech.com"
              target="_blank"
              rel="noopener noreferrer"
              class="underline"
              :style="{ color: 'var(--color-primary)' }"
            >816tech</a>, a Kansas City company that installs physical security and networks and writes
            the software to connect them. It has one maintainer, who also does field installation work,
            so plan for a time when that person is not available.
          </p>
          <p class="leading-relaxed" :style="{ color: 'var(--color-content-secondary)' }">
            A dedicated instance runs the same MIT-licensed binaries you can download, and its signing keys,
            database and encryption key are yours, so you can move it to your own servers.
          </p>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="section pt-0" :style="{ backgroundColor: 'var(--color-background)' }">
      <div class="container">
        <div
          class="max-w-3xl mx-auto text-center p-8 rounded-lg"
          :style="{ backgroundColor: 'var(--color-background-alt)', border: '1px solid var(--color-border)' }"
        >
          <h2 class="text-2xl sm:text-3xl font-bold mb-3" :style="{ color: 'var(--color-content-primary)' }">
            Try a live instance
          </h2>
          <p class="leading-relaxed mb-6" :style="{ color: 'var(--color-content-secondary)' }">
            We will give you read-only access to a live instance, and walk through your first thirty days
            with the customers you already have.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a
              href="mailto:info@stone-age.io?subject=Dedicated%20instance%20for%20integrators"
              class="btn btn-primary inline-flex items-center justify-center px-6 py-3 rounded-md font-medium"
            >Get demo access</a>
            <a
              href="https://docs.stone-age.io"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center px-6 py-3 rounded-md font-medium border"
              :style="{ borderColor: 'var(--color-primary)', color: 'var(--color-primary)' }"
            >Read the docs</a>
          </div>
          <p class="text-xs mt-6" :style="{ color: 'var(--color-content-secondary)' }">
            Demo access is a read-only login to a reference environment. Its traffic is generated on
            purpose: a few hundred users and tens of thousands of events a month, so you can see it
            with realistic traffic before you have traffic of your own.
          </p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
/**
 * For Integrators — audience page for integrators and MSPs.
 *
 * Opens with tenant separation, because that is what running many customers
 * needs first. In the assistants section, state the guardrails before the
 * capability.
 *
 * Access Control, Kiosk, and Helpdesk are reference applications (see
 * BuiltOnView); mention one only as an example, and say so.
 *
 * Every claim here is backed by shipped behavior. Do not add a capability claim
 * that isn't demonstrable on the reference instance.
 */

// Scoped to shipped behavior: the rule engine's gateway is bidirectional HTTP,
// MQTT is native to the bus, and the scheduler covers pull-only APIs. Nothing here
// claims control of another vendor's access decisions.
//
// "Cloud platforms too" is the same gateway and scheduler pointed at a SaaS API,
// plus nats-auth-manager refreshing its tokens into the tenant's own KV. Four
// cards, so the grid is two by two rather than three plus an orphan. Categories
// only: name a vendor here once a recipe for it ships, not before.
const bridgingPoints = [
  {
    title: 'Webhooks in',
    body: 'A system that can post a webhook becomes events on your bus. The gateway verifies the signature, publishes to a subject you choose, and answers the sender immediately so nothing upstream waits on you.',
  },
  {
    title: 'API calls out',
    body: 'Rules call external APIs with retry and backoff, and a cron schedule polls anything that only offers a pull interface. Both use the same YAML syntax and run in one binary.',
  },
  {
    title: 'MQTT and agents',
    body: 'Devices already speaking MQTT 3.1.1 connect straight to the bus once its MQTT listener is switched on, and the edge agent covers the servers and gateways in the closet. Nothing has to be re-flashed to become visible.',
  },
  {
    title: 'Cloud platforms too',
    body: 'Router management clouds, energy monitoring portals, and business SaaS (CRMs, ERPs, ticketing) your customers already run become subjects on the same bus. The gateway takes their webhooks, the scheduler polls their APIs, and their tokens refresh themselves. One rule can act on physical equipment and cloud software together.',
  },
];

const structuralArguments = [
  {
    title: 'Nobody can end-of-life you',
    body: 'The source is MIT-licensed, and the data and keys are yours. If we stopped tomorrow, the binaries on your own servers would keep running, and you or anyone you hire could maintain the code.',
  },
  {
    title: 'Your customer stays your customer',
    body: 'A dedicated instance runs under your brand and your domains. Your customers sign in there, and you set the price and send the invoice.',
  },
];

const iacPoints = [
  'Every thing, location, and type pulls down as plain YAML, one file per record, diffable in any editor.',
  'apply creates and updates records in batches and never deletes one, so a mistake stays recoverable.',
  'Typed flags for one-off changes: create a location, a thing type, or a device without opening a browser.',
  'The same CLI reads and writes NATS subjects and JetStream KV, so commissioning and troubleshooting are one tool.',
];

// Accuracy constraint: `stone apply` has no confirmation
// prompt and no --yes flag. Its only flag is --workspace. An assistant holding a
// write credential can run it unattended, and any confirmation a reader has seen
// came from their agent harness asking to run a shell command, not from us. So do
// not restore the old "it proposes a diff, it does not press the button" card, and
// do not describe the review step as something the tooling enforces.
//
// What the tooling does enforce, and what these cards may therefore claim:
//   - apply creates and updates only; it never deletes absent records.
//   - entity delete and the destructive JetStream verbs prompt, and skipping the
//     prompt requires an explicit -y/--yes.
//   - auth login is interactive; the skill states an agent cannot supply credentials.
//   - a read-only role exists and can hold no write capability at all.
//   - collection rules are evaluated server-side on every request.
const guardrails = [
  {
    title: 'The change arrives as a diff',
    body: 'The assistant edits YAML in a git workspace, so git diff shows exactly which records would change. Applying the change is a separate command, and the settings in your own agent decide whether it can run that without asking you.',
  },
  {
    title: 'apply adds and updates, and never deletes',
    body: 'A bad proposal can leave you with a record to correct, but apply cannot delete one. Removing something is a different command, which asks first unless it is given an explicit flag.',
  },
  {
    title: 'A read-only role',
    body: 'Give the assistant a login with the viewer role, and it can read the inventory but cannot change it.',
  },
  {
    title: 'It cannot log itself in',
    body: 'Authentication is interactive by design. Credentials come from a person; an agent cannot mint its own session.',
  },
  {
    title: 'Enforced server-side on every request',
    body: 'The server checks the access rules each time, whatever the assistant was told to do and whichever agent holds the credential.',
    span: true,
  },
];

// Dedicated plan cost by fleet shape: $499 covers the first ten sites across the
// instance, $29 each thereafter. Keep in sync with the Dedicated card in
// CallToAction. Cells are computed so the grid cannot disagree with these
// constants. The one-site-per-org floor never binds here because every average
// is at least 3.
const DEDICATED_BASE = 499;
const DEDICATED_INCLUDED_SITES = 10;
const DEDICATED_SITE_PRICE = 29;

const fleetOrgCounts = [10, 15, 20, 25];
const fleetSiteAverages = [3, 5, 8];

const dedicatedMonthly = (sites) =>
  DEDICATED_BASE + Math.max(0, sites - DEDICATED_INCLUDED_SITES) * DEDICATED_SITE_PRICE;

const money = (amount) => `$${amount.toLocaleString('en-US')}`;

const isolationPoints = [
  {
    title: 'Per-customer NATS account',
    body: 'Each credential is signed for one organization and gives no access to any other. Crossing accounts takes an export and a matching import that you create.',
  },
  {
    title: 'Per-customer Nebula CA',
    body: 'Each organization gets its own certificate authority for the overlay network, so network-level separation matches the tenancy model.',
  },
  {
    title: 'Your keys on a dedicated box',
    body: 'On a dedicated instance the signing keys, database, and encryption key are yours. They are not shared with any other provider.',
  },
];
</script>

<style scoped>
/* Diagram primitives live in assets/css/diagrams.css — two pages use them. */
</style>
