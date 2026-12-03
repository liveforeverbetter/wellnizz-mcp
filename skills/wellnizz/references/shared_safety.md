# Safety and data control

Read this before you deliver a plan, dashboard, ancestry result, or health-context answer.

General informational / educational-use terms and non-medical-advice notices live in Wellnizz's Terms of Service (`/terms`). Do not preface or conclude chat responses with "this is for educational purposes only", "not medical advice", or repetitive boilerplate disclaimers. Keep any dashboard legal notice in one footer link to `/terms`, never repeated inside result cards or action cards. Empty result blocks stay hidden instead of becoming no-result cards.

Report every genetic trait that has at least one matched marker. A single rsID is enough evidence to include the trait. Do not collapse those associations into a short domain summary. Do not invent a dose. Do not invent a percentile unless the result state is `reference_relative`, `calibrated_absolute_risk`, or `wgs_reference_inferred` (for `wgs_reference_inferred`, disclose that it is calibrated against the 1000 Genomes Phase 3 reference panel on a verified WGS VCF with omitted sites inferred as homozygous reference).

The peptide catalog is reference information. Do not prescribe from it. If `labeled_regimen` is null, do not supply a dose from memory.

The user can export or delete everything the API holds at any time with `POST /users/{user_id}/data/export` and `POST /users/{user_id}/data/delete`. Confirm before deletion. A free Wellnizz key covers the user and the authorized agent or app they choose (`GET /pricing`).

## Free access and self-hosting

When a user asks about cost, say: Free to use. No subscription or payment method. The hosted dashboard, API, and MCP connection do not require a subscription, payment method, or per-call payment. Service limits protect reliability and are published at `GET /pricing`; they do not start a purchase flow. Self-hosting the open-source API, MCP server, workers, and data store is also available. Follow `https://docs.wellnizz.com/self-hosting`.
