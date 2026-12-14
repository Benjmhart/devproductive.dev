+++
title = "Work"
description = "What I've built and run: engineering at MLabs, Rust and Cardano work, payments, and full-stack JavaScript before that."
+++

I'm the CTO of [MLabs](https://mlabs.city), a Rust and Haskell consultancy. My side projects are on the
[home page](/); this page is the day job.

## Career

I joined MLabs in March 2020 as an API designer and consulting developer. I became architect and technical lead in
February 2021, Director of Cardano Operations in October 2021, and CTO in September 2023. CTO at a small consultancy
is not the same job as CTO at a large engineering organization: I still write and review code.

During the 2022–23 demand peak I led MLabs' international engineering organization through fast growth, to up to 100
developers working on more than 20 client engagements at once.

From February 2018 to March 2020 I was a full-stack developer and consultant at Finnovate in Toronto, helping SaaS
companies with React, React Native and MongoDB.

From March 2012 to February 2018 I was trainer and implementation manager at AdvancePro, an ERP, warehouse and
inventory add-on for QuickBooks Desktop. I led ERP implementations from planning to go-live, including SAP
integrations.

## Juspay: PureScript to Haskell

Juspay, a
payments company, was my first MLabs client. I started on a cross-database query language with a data-access layer and
a distributed evaluation engine. A JSON-schema tool, Medea, spun out of that work, and I'm one of its contributors.

Then I moved to Juspay's port from PureScript to Haskell, on their EulerHS framework. I hand-built the customer API
service in Haskell and shipped it bug-free. The project then moved to a compiler. I didn't design the compiler; I
wrote many of the shims and hand annotations that let more of the PureScript go through it.

## Liqwid: a Cardano lending protocol

In February 2021 [Liqwid](https://liqwid.finance), a lending protocol on Cardano, had built its backend but none of its smart contracts. I was brought
in to work out what to build and how it would all work, and I specced the smart-contract architecture in flow
charts, Markdown and Haskell types and prototypes, alongside the client's backend team. I owned the engagement end
to end from 2021 to 2023.

What I'd do differently: launch earlier. We spent a long time chasing something a distributed system can't deliver,
and settled on compromises the client could have launched with, and earned revenue on, much sooner.

For PlayerMint, another MLabs client in 2020–21, I designed the initial implementation and specified its smart
contracts.

## Shared open source for Cardano

Several clients asked us to help them ship on Cardano while the platform was new and unstable. We delivered for them
together, through shared open-source projects.

I was the founding architect of the [Cardano Transaction Library](https://github.com/Plutonomicon/cardano-transaction-lib),
doing its initial design and implementation from December 2021, and in 2026 I project-managed its funded milestones.
I was involved in Plutarch's creation as a design consultant to the team that built it. In 2026 I did hands-on Nix
and Haskell toolchain work on LambdaBuffers, including its GHC 9.6 to 9.12 migration.

In 2024 I co-chaired Intersect's Core Infrastructure Roadmap
working group.

## Running engineering at MLabs

I delivered client work in both Haskell and Rust, by what each client needed, and I write production Rust myself.
With our COO I implemented the ISO 27001
management system and got the firm ready for its audit, which meant getting developers to change how they worked.

I wrote or introduced the standards our teams work from: a handbook, a review checklist, CI templates, Nix setups,
security standards and code style guides. We also started a line of identity and certificate work: Keycloak, OpenBao
and PKI upgrade testing.

## AI-assisted development

I built and ran MLabs' firm-wide AI-assisted development program, which reached about 30 developers. We set rules for
agent key access, for environments, and for what an agent may do without a person in the loop. We measured token
spend, incidents before and after (with DORA metrics), and the cases where agents broke those rules, then fixed the
root causes. I set code-review standards for AI-written code and human-written code alike.

I also built a multi-agent Claude Code system that runs MLabs' marketing, CRM and operations work.

## Finnovate

I was the primary backend developer on TokenPlay, a blockchain game distribution platform, and took over its Solidity smart
contracts when the lead contract developer left. I worked on
Fincharm,
Finnovate's white-label finance-education platform, a multi-tenant SaaS. I also built Shopify apps: a product
recommender, and a live personal-shopper tool on Shopify and Facebook.

## Governance, talks and writing

- Member, Rust Foundation C/C++ porting working group (2026–).
- Member, Intersect Technical Steering Committee (2024–25).
- Co-chair, Intersect Core Infrastructure Roadmap Working Group (2024).
- Co-chair, Cardano DeFi Alliance (2022–24).
- Co-chair, Cardano Developer Experience Working Group (2022–23).
- Guest, Radix Podcast (Sep 2023); interviews on the Cardano Forum (2022).
- Articles on the MLabs blog (mlabs.city) on Keycloak upgrade failures and advisories, migrating OpenBao plugins,
  and herdr-queues (2026).

## Contact

[contact@devproductive.dev](mailto:contact@devproductive.dev) · [Full CV (PDF)](/ben-hart-resume.pdf)
