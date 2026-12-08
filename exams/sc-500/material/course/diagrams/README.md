# SC-500 Reusable Diagrams

Original, mechanism-first SVGs reconciled with the objective atlases on
**2026-12-07**. No Microsoft figures or assessment content are copied.

## Objective-complete set

The [objective SVG index](objectives/README.md) links one reusable SVG for each
of the **87 objectives**, retaining all **118 subskill IDs**, causal questions,
node/edge relationships, failure boundaries, and source links. These are native
vectors, not screenshots or HTML embedded inside images.

Use the [visual coverage index](../VISUAL-COVERAGE.html) for the corresponding
HTML cards and four landscape PDF atlases. Material coverage does not establish
learner understanding or provide a complete deployment architecture.

## Compact overview

These four maps remain selective; they do not replace the objective-complete set.

| Root question | Reusable overview | Detailed examples |
| --- | --- | --- |
| Which operation needs authorization? | [Key Vault planes](d1-authorization-planes.svg) | [Conditional Access](objectives/d1-o02.svg), [authentication strengths](objectives/d1-o03.svg), [vault permissions](objectives/d1-o09.svg) |
| Which endpoint does the client reach? | [Private path](d2-private-path.svg) | [Storage paths](objectives/d2-o02.svg), [SAS authorization](objectives/d2-o04.svg), [SQL data boundaries](objectives/d2-o05.svg) |
| Which requests pass the enforcement point? | [AI Gateway](d3-ai-gateway.svg) | [Agent access](objectives/d3-o04.svg), [AI controls](../objective-atlas/d3-atlas.html), [VM scanning](objectives/d4-o05.svg) |
| Which transport hop is protected? | [CEF collection](d4-cef-collection.svg) | [All collection and retention objectives](../objective-atlas/d4-atlas.html) |

Open the [overview gallery](../MECHANISM-MAPS.html) or its
[one-page PDF](../MECHANISM-MAPS.pdf). The gallery embeds these four SVGs.

## Official figures and corrections

The [official image inventory](../OFFICIAL-DIAGRAMS.html) links the 235 image
references found across all 412 published course units (233 distinct URLs).
It includes the authentication spectrum, identity architecture, and Conditional
Access MFA flow. Linked course figures are not local original diagrams, and
an image-reference inventory is not pixel-by-pixel inspection.

Read the [course/product cautions](../README.md#course-versus-product-cautions):
passwordless is not necessarily phishing-resistant; Purge Operator is not
object purge permission; agent-role and scanning support must be checked;
Basic query periods and ingestion endpoints must follow current product docs.

## Keeping representations consistent

- Edit the relevant objective card in the HTML atlas first, then refresh its
  matching objective SVG. Preserve arrows, comparison symbols, wording,
  subskill IDs, accessible descriptions, and clickable source links.
- Edit overview SVGs directly; keep their gallery descriptions consistent.
- Review the related cheat sheet and domain one-pager when a mechanism changes.
  Regenerate their HTML/PDF outputs as described in the
  [revision-asset guide](../../cheat-sheets/README.md#updating-and-printing).
- Validate exact objective/subskill coverage, SVG text bounds, local links,
  and PDF text, pagination, orientation, and clipping after regeneration.
