---
title: Multi-tenant governed AI revenue platform
summary: A multi-tenant control plane and connector runtime for AI-assisted outreach, voice orchestration, scheduling, and human-reviewed outcomes — designed so uncertain external actions lock instead of repeating.
sector: B2B SaaS / Governed AI
scale: 94 test files · 9 connector adapters
role: Architecture and full-stack platform delivery
tools: Next.js, TypeScript, Turso / libSQL, SQLite, Twilio, Vapi, Nylas, Apollo, Docker
client_work: true
featured: false
order: 6
outcome: A verifiable integration platform where tenant policy, idempotency locks, signed webhooks, and human approval sit between AI assistants and every external write.
---

## Context

Most AI sales and outreach tools wire a model straight into phone calls, email sends, and calendar bookings. When a provider times out or an assistant misreads a policy, the failure is silent and expensive — duplicate calls, unapproved emails, double-booked slots, or cross-tenant data leaks.

This engagement built a multi-tenant revenue operating system covering the full loop from prospect sourcing and ICP qualification through voice, SMS, email, calendar booking, human review, and outcome attribution — built with explicit runtime boundaries before opening live external writes.

## Challenge

Four failure modes had to be eliminated by architecture rather than prompt instructions:

- **Cross-tenant drift.** Every workspace spans missions, leads, conversations, appointments, opportunities, connector configs, and audit trails. A single tenant header or reused client ID must never reassign another organization's record.
- **Ambiguous external writes.** When a voice assistant triggers an email send, calendar booking, or outbound call and the provider times out, retrying automatically risks duplicate customer contact or double bookings.
- **Unverified provider traffic.** Inbound callbacks from telephony, voice orchestration, and email/calendar providers cannot resolve a tenant or enqueue work until cryptographic authenticity is verified.
- **Blurred demo vs. live state.** Teams need a working test platform with deterministic contract harnesses and fixtures, without ever mistaking a simulated response for a live provider result.

## Architecture

<figure class="article-diagram" style="margin:2rem 0;padding:1.25rem;background:#f5f0e5;border:1px solid rgba(24,55,42,0.14);border-radius:4px">
  <div class="diagram-shell">
    <svg viewBox="0 0 920 560" role="img" aria-labelledby="ai-rev-arch-title ai-rev-arch-desc" xmlns="http://www.w3.org/2000/svg" style="display:block;width:100%;height:auto">
      <title id="ai-rev-arch-title">Multi-tenant governed AI revenue platform architecture</title>
      <desc id="ai-rev-arch-desc">Layered architecture showing the Browser control plane and public site calling a Next.js App Router API gateway, guarded by server-side tenant, membership, and role policy plus durable action locks and a transactional Turso/libSQL or SQLite store. Connector Runtime v2 isolates external providers (Twilio, Vapi, Gmail and Calendar via Nylas, Apollo, catalog, CRM, social, and sovereign node) behind contract harnesses, idempotent canonical events, an outbox, and signature-verified inbound webhooks.</desc>
      <defs>
        <marker id="arr-ink" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
          <path d="M0 1 L10 5 L0 9 z" fill="#18372a"/>
        </marker>
        <marker id="arr-gold" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
          <path d="M0 1 L10 5 L0 9 z" fill="#8a6a22"/>
        </marker>
      </defs>
      <style>
        .r-bg{fill:#f5f0e5}
        .r-panel{fill:#ebe3d3;stroke:rgba(24,55,42,0.26);stroke-width:1.2}
        .r-box{fill:#ffffff;stroke:#18372a;stroke-width:1.4}
        .r-gate{fill:#e8b54a;stroke:#8a6a22;stroke-width:1.6}
        .r-inkbox{fill:#18372a;stroke:#18372a;stroke-width:1.4}
        .r-ext{fill:#f5f0e5;stroke:#18372a;stroke-width:1.2;stroke-dasharray:5 4}
        .r-h{font-family:'Instrument Sans',system-ui,sans-serif;font-size:19px;font-weight:600;fill:#18372a;letter-spacing:-0.02em}
        .r-k{font-family:'Geist Mono',ui-monospace,monospace;font-size:12px;fill:#6a7a6f;letter-spacing:0.1em}
        .r-t{font-family:'Instrument Sans',system-ui,sans-serif;font-size:13px;font-weight:600;fill:#18372a}
        .r-t-inv{font-family:'Instrument Sans',system-ui,sans-serif;font-size:13px;font-weight:600;fill:#f5f0e5}
        .r-s{font-family:'Geist Mono',ui-monospace,monospace;font-size:12px;fill:#45564b}
        .r-s-inv{font-family:'Geist Mono',ui-monospace,monospace;font-size:12px;fill:rgba(245,240,229,0.78)}
        .r-s-gold{font-family:'Geist Mono',ui-monospace,monospace;font-size:12px;fill:#18372a}
        .r-edge{fill:none;stroke:#18372a;stroke-width:1.6;marker-end:url(#arr-ink)}
        .r-edge-dash{fill:none;stroke:#8a6a22;stroke-width:1.5;stroke-dasharray:5 4;marker-end:url(#arr-gold)}
        .r-edge-bi{fill:none;stroke:#18372a;stroke-width:1.4;marker-end:url(#arr-ink);marker-start:url(#arr-ink)}
      </defs>

      <rect class="r-bg" width="920" height="560"/>

      <text class="r-k" x="28" y="34">SYSTEM TOPOLOGY · POLICY BEFORE EXECUTION</text>
      <text class="r-h" x="28" y="60">Multi-tenant governed AI revenue platform</text>

      <!-- Layer 1: Client & Public Surfaces -->
      <rect class="r-panel" x="28" y="84" width="864" height="72" rx="2"/>
      <text class="r-k" x="44" y="106">SURFACES</text>
      <rect class="r-box" x="44" y="116" width="250" height="30" rx="2"/>
      <text class="r-t" x="169" y="136" text-anchor="middle">Public site &amp; onboarding</text>
      <rect class="r-box" x="314" y="116" width="286" height="30" rx="2"/>
      <text class="r-t" x="457" y="136" text-anchor="middle">Tenant control plane (/app/:org/:ws)</text>
      <rect class="r-box" x="620" y="116" width="256" height="30" rx="2"/>
      <text class="r-t" x="748" y="136" text-anchor="middle">Human review &amp; approvals</text>

      <!-- Arrows Surfaces -> API -->
      <line class="r-edge" x1="169" y1="156" x2="169" y2="184"/>
      <line class="r-edge" x1="457" y1="156" x2="457" y2="184"/>
      <line class="r-edge" x1="748" y1="156" x2="748" y2="184"/>

      <!-- Layer 2: Next.js Gateway + Policy & Locks -->
      <rect class="r-panel" x="28" y="186" width="864" height="106" rx="2"/>
      <text class="r-k" x="44" y="208">NEXT.JS APP ROUTER · SAME-ORIGIN /API GATEWAY</text>
      <rect class="r-box" x="44" y="218" width="250" height="60" rx="2"/>
      <text class="r-t" x="169" y="242" text-anchor="middle">Named route handlers</text>
      <text class="r-s" x="169" y="262" text-anchor="middle">missions · leads · calls · appts</text>

      <rect class="r-gate" x="314" y="218" width="286" height="60" rx="2"/>
      <text class="r-t" x="457" y="242" text-anchor="middle">Tenant, role &amp; policy guard</text>
      <text class="r-s-gold" x="457" y="262" text-anchor="middle">membership · org_id · approval gate</text>

      <rect class="r-gate" x="620" y="218" width="256" height="60" rx="2"/>
      <text class="r-t" x="748" y="242" text-anchor="middle">Durable action locks</text>
      <text class="r-s-gold" x="748" y="262" text-anchor="middle">pending → done | uncertain</text>

      <line class="r-edge" x1="294" y1="248" x2="312" y2="248"/>
      <line class="r-edge" x1="600" y1="248" x2="618" y2="248"/>

      <!-- Arrows Gateway -> Persistence & Connector Runtime -->
      <line class="r-edge" x1="240" y1="292" x2="240" y2="322"/>
      <line class="r-edge" x1="640" y1="292" x2="640" y2="322"/>

      <!-- Layer 3: Persistence & Connector Runtime -->
      <rect class="r-inkbox" x="28" y="324" width="388" height="104" rx="2"/>
      <text class="r-s-inv" x="46" y="348">DATA &amp; AUDIT STORE (WAL / LIBSQL)</text>
      <text class="r-t-inv" x="46" y="372">Turso (Vercel) · SQLite (Docker)</text>
      <text class="r-s-inv" x="46" y="394">org-scoped rows · optimistic versions</text>
      <text class="r-s-inv" x="46" y="414">canonical events · outbox · audit_events</text>

      <rect class="r-panel" x="436" y="324" width="456" height="104" rx="2"/>
      <text class="r-k" x="454" y="348">CONNECTOR RUNTIME V2</text>
      <rect class="r-box" x="454" y="358" width="132" height="56" rx="2"/>
      <text class="r-t" x="520" y="382" text-anchor="middle">Contract</text>
      <text class="r-s" x="520" y="400" text-anchor="middle">harness</text>
      <rect class="r-box" x="598" y="358" width="132" height="56" rx="2"/>
      <text class="r-t" x="664" y="382" text-anchor="middle">Event norm</text>
      <text class="r-s" x="664" y="400" text-anchor="middle">dedupe key</text>
      <rect class="r-box" x="742" y="358" width="132" height="56" rx="2"/>
      <text class="r-t" x="808" y="382" text-anchor="middle">Signed</text>
      <text class="r-s" x="808" y="400" text-anchor="middle">webhooks</text>

      <line class="r-edge-bi" x1="416" y1="376" x2="434" y2="376"/>

      <!-- Arrows Connector Runtime -> External Providers -->
      <line class="r-edge-dash" x1="520" y1="428" x2="520" y2="462"/>
      <line class="r-edge-dash" x1="664" y1="428" x2="664" y2="462"/>
      <line class="r-edge-dash" x1="808" y1="428" x2="808" y2="462"/>

      <!-- Layer 4: External Providers -->
      <rect class="r-ext" x="28" y="464" width="864" height="68" rx="2"/>
      <text class="r-k" x="44" y="486">EXTERNAL PROVIDERS · FAIL-CLOSED, OPT-IN PROBES &amp; VERIFIED CALLBACKS</text>
      <text class="r-s" x="44" y="512">Twilio · Vapi · Nylas (Gmail/Cal) · Apollo · Catalog · CRM · Social · Sovereign node</text>

      <!-- Legend -->
      <rect x="28" y="542" width="12" height="8" fill="#e8b54a" stroke="#8a6a22"/>
      <text class="r-s" x="46" y="550">Policy / lock gate</text>
      <line x1="210" y1="546" x2="244" y2="546" stroke="#18372a" stroke-width="1.6"/>
      <text class="r-s" x="252" y="550">Internal synchronous path</text>
      <line x1="470" y1="546" x2="504" y2="546" stroke="#8a6a22" stroke-width="1.5" stroke-dasharray="5 4"/>
      <text class="r-s" x="512" y="550">Gated external boundary (opt-in / verified)</text>
    </svg>
  </div>
  <figcaption style="font-family:'Geist Mono',ui-monospace,monospace;font-size:0.75rem;color:#6a7a6f;margin-top:0.85rem;text-align:left">Every AI action passes through server-side tenant policy and a durable operation lock before crossing an external provider boundary. Ambiguous outcomes stay locked for human review.</figcaption>
</figure>

## Approach

The system runs as a single Next.js App Router application serving both the public surface and a multi-tenant control plane (`/app/:orgId/:workspace`), backed by an async Turso/libSQL runtime on Vercel and a WAL-mode SQLite runtime for local/container deployments.

- **Strict tenant and concurrency boundaries.** Every operational record carries `org_id`. Membership and role checks execute server-side on every request, cross-tenant ID collisions roll back inside transactions, and snapshot updates require `expectedVersion` optimistic concurrency so stale clients cannot silently overwrite newer work.
- **Fail-closed Connector Runtime v2.** All nine provider adapters share a versioned `connector-config.v2` schema that rejects secret-shaped values recursively. Events normalize into `integration-event.v1` envelopes deduplicated by `(org_id, provider, idempotency_key)` and persisted alongside durable outbox jobs. Inbound Twilio (HMAC-SHA1), Vapi (constant-time bearer), and Nylas (HMAC-SHA256) callbacks verify authenticity before resolving a tenant, with sensitive fields redacted before logging.
- **Durable locks on AI-triggered actions.** Voice-initiated email sends, calendar bookings, and outbound calls record a `voice_action_operations` lock (`pending` → `done` or `uncertain`) keyed by organization and operation hash before any mutating provider call starts. Overlapping bookings are rejected while another is in flight, and ambiguous provider timeouts stay locked until a human checks the provider and explicitly resolves them.
- **Safe schema evolution and release verification.** Additive Turso upgrades validate columns, foreign keys, unique constraints, and row counts inside a single transaction before updating the setup marker. Automated release checks pair TypeScript, ESLint, 94 test files, production builds, and browser verification.

<div class="architecture-flow">
  <span>Tenant &amp; role<br>policy guard</span>
  <span>Durable action<br>lock</span>
  <span>Connector<br>Runtime v2</span>
  <span>Audit &amp; human<br>review</span>
</div>

## Result

A developer-ready, multi-tenant governed AI platform where the same contract, isolation, and safety boundaries hold from local SQLite containers through hosted Turso deployments:

- Cross-tenant writes, foreign ID collisions, and stale snapshot overwrites are rejected transactionally.
- Every connector carries a deterministic contract harness, normalized event schema, idempotency key, outbox job, and audit receipt — keeping simulated results visibly distinct from live provider calls (`external_call=0`).
- Live external writes remain gated behind server-side credentials, human approval, and verified callbacks, with uncertain operations surfacing for explicit review instead of retrying blindly.

*Note: This work is an actively developed test and integration platform, not yet a production-deployed system; final SSO, secret-manager integration, and credentialed provider acceptance remain open before live customer traffic.*
