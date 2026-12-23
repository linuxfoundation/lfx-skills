---
name: lfx-architecture-review
description: >
  How to get an LFX change through architecture review: when a change needs
  one, which GitHub item to label `architecture-review` (an epic, a pull
  request, or both), what `docs/architecture.md` must contain to be
  reviewable, and how the automated reviewer runs and re-runs. Use when
  writing or updating `docs/architecture.md`, planning a new service, a new
  cross-service contract, a new third-party integration or an authorization
  model change, or when asked "does this need architecture review", "how do I
  request an architecture review", "what goes in architecture.md", "the
  architecture-review label", "the review bot deferred my epic", or
  "/arch-review re-review". Do not use for code-level design inside one
  service, code review or security review of a branch
  (`/lfx-skills:lfx-pre-pr-review`), or platform composition questions
  (`/lfx-skills:lfx-platform-architecture`).
allowed-tools: Read, Glob, Grep
---

<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: MIT -->

# LFX Architecture Review

Architecture review looks at **intercomponent architecture**: how a service
fits into the platform. That means everything that calls or triggers it,
everything it calls or publishes to, how each of those connections is
authenticated and authorized, and what data it owns. It does not look at how
the code inside one service is organized.

Reviews are requested with the `architecture-review` GitHub label. An
automated reviewer picks up labeled items, posts its findings as a comment,
and hands anything it can't settle to a human architect.

## When a change needs architecture review

Request review when a change:

- adds a new service or repository;
- adds or changes an OpenFGA type, relation or inheritance;
- adds or changes a contract between repos (API, NATS subject, KV bucket,
  index message, event);
- syncs or merges data between v1 and v2 systems;
- puts business logic or authorization decisions in a UI;
- adds a third-party integration or bridges authentication between systems;
- changes data governance (what is stored, where, who can see it);
- makes bulk changes to production data.

No review is needed for changes that stay inside one service: internal code
structure, additive attributes on an existing resource, UX-only changes,
routine maintenance and dependency updates. If an epic touches no
intercomponent architecture, it can say so and skip the label.

## What to label

Label the GitHub item that carries the architecture. Each labeled item is
reviewed on its own; labeling one does not review another item it links to.

- **A pull request adding or changing `docs/architecture.md`.** This is the
  preferred artifact. Keep the pull request to just that file: don't bundle
  code or other documents into it.
- **An epic (GitHub issue).** The epic description must either contain the
  architecture content below itself, or link to the `docs/architecture.md`
  it adds or changes. For a change to an existing service, show the new or
  changed connections and say what is unchanged.

A plan or spec that mixes architecture with an engineering plan, a cutover
plan or code detail is **not reviewable as architecture**, and labeling it
won't help. Pull the architecture out into `docs/architecture.md`.

## Where content goes

`docs/architecture.md`, in the service's own repository, holds only the
intercomponent architecture. Use exactly that path (not a top-level
`ARCHITECTURE.md`); documentation tooling picks it up from there.

It must **stand on its own**: a reviewer should be able to approve it
without opening any other file. Write the needed information into the
document rather than pointing elsewhere. Avoid scattering "see file X"
references through the text.

Other material, such as code internals, data schemas, cutover plans or
operational runbooks, is not architecture. If a repo has such documents, they
live in other files under `docs/` and get engineering review, not
architecture review. These are named only for contrast: none is required, and
none belongs in the architecture pull request.

Describe the **target** architecture. Decisions, alternatives and history go
in the pull request or epic discussion, not in the document.

## What `docs/architecture.md` must contain

1. **System-context diagram in Mermaid**, inline in the document:
   - *Inbound:* every caller, consumer, scheduled job, event stream and
     webhook that reaches the service.
   - *Outbound:* every downstream component and third-party service it calls
     or publishes to, including data stores, streams, caches and secret
     stores.
   - *Authentication and authorization on every edge.*
   - *Boundaries:* group by system or trust boundary (the service, the
     identity provider, platform services, external vendors).
   - *Status:* solid lines exist today, dashed lines are planned; say so in
     the text.
2. **Inbound authentication and authorization.** For each caller: what
   proves who it is (ID token, access token, machine credential, signed
   request, and so on) and what limits what it may do (gateway rule, OpenFGA
   relation, scope, allow-list). "Internal" or "trusted network" is not an
   answer.
3. **Outbound authentication and authorization.** For each downstream call:
   which identity the service uses (its own machine client, the caller's
   token, an API key), what that identity may do, how the credential is
   delivered and rotated, and whether the call acts for the caller or with
   the service's own authority.
4. **Integrations table** with system, direction (inbound, outbound, owned),
   purpose, protocol or subject, authentication and authorization, and
   status. It must agree with the diagram.
5. **Ownership.** What the service owns (contracts, streams, stores) and what
   it doesn't. Name the source of truth for each data set, and say whether
   derived data can be rebuilt from it.
6. **Data held.** What each owned store holds, what is sensitive
   (credentials, tokens), what is deliberately not stored, deletion
   behavior, backfill, and who provisions the store. Stores provisioned the
   standard platform way can say "common platform backup and retention".
7. **Sequence diagrams for non-trivial flows** (outboxes, event consumers,
   reconciliation, backfill, migration coexistence), with the rules for
   ordering, duplicates, retries and failure. "Eventually consistent" alone
   is not an explanation.
8. **Planned versus existing** is marked in the diagram and the text.

Where they apply, also cover:

- the OpenFGA types and relations the service expects, and the indexed
  resource type names;
- the user key and how legacy identifiers map to it;
- for a phased migration, how old and new systems coexist (routes,
  deployments, databases, connectivity) and whether both work at once;
- why existing central capabilities (query service, shared email service)
  are or aren't used.

Use these component terms, and define any other term the first time it
appears: a *single-page app (SPA)* authenticates the user from the browser
with PKCE, and its *backend-for-frontend (BFF)* holds no user tokens or
session. The BFF may hold its own machine credentials for limited calls; show
them like any other outbound connection. A *server-side-rendered (SSR) app*
authenticates the browser to its *UI backend* with a cookie, and the UI
backend holds the user's tokens. A *backend service* is a REST API behind the
gateway.

### Skeleton

````markdown
# <Service> Architecture

Scope: how this service fits into the platform.

## Overview
What the service is for; which system is the source of truth.

## System context
Solid lines exist today; dashed lines are planned.

```mermaid
flowchart LR
    subgraph callers["Callers"]
        c1["Consumer"]
    end
    subgraph svc["This service"]
        h["Handlers"]
        w["Worker / consumer"]
    end
    subgraph idp["Identity provider"]
        api["Management API"]
    end
    db[("Data store")]
    ext["Third-party service"]

    c1 -- "protocol / subject; authn; authz" --> h
    h -- "machine client; scopes" --> api
    w -- "credential; scopes" --> ext
    w -. "planned; credential; authz" .-> db
```

## Integrations
| System | Direction | Purpose | Protocol / subject | Authentication / authorization | Status |
| --- | --- | --- | --- | --- | --- |

## <Non-trivial flow>
Sequence diagram, plus ordering, retry and failure rules.

## Data held
What is stored, sensitivity, deletion, provisioning.

## What the service owns / does not own
````

Keep the diagram and table current: a later change that adds, removes or
alters an integration, store or authentication path updates them in the
same change.

## How the review runs

- Add the `architecture-review` label to the open epic or pull request.
  Draft pull requests are skipped until marked ready for review.
- The reviewer posts one comment with an outcome and findings. It may hand
  the item to a human architect for the parts it can't settle.
- **Leave the label on.** It is what tells the reviewer to keep watching the
  item; removing it stops the watch.
- Answer findings by **changing the artifact** (the document, or the epic
  description), not only by replying in comments.
- When ready for another look, comment `/arch-review re-review` on the item.
  A reviewed item that wasn't approved is not reviewed again until someone
  asks. An approved pull request is re-reviewed automatically when new
  commits are pushed.
- The label does not block merging.
- If the label gets no response at all, the repository may not be set up for
  the reviewer yet. Ask the DevOps team to onboard it.

## Agent checklist

When helping a developer request review:

1. Confirm the change crosses a component boundary (see the trigger list).
2. Find or draft `docs/architecture.md` in the owning repo, following the
   contents and skeleton above. Move architecture content out of any plan or
   spec; leave the rest where it is.
3. Check every edge in the diagram has authentication and authorization, the
   table matches the diagram, and planned items are marked.
4. Open the pull request with only `docs/architecture.md` and the
   `architecture-review` label (`gh pr create --label architecture-review`).
5. If there is an epic, link the pull request from its description. If the
   epic was already reviewed, comment `/arch-review re-review` on it.
