# Signs in Context Data Decision Guide

## Controlled-Vocabulary Crosswalk

### URI Relation Mapping 

| Value | Use when | RDF export |
|---|---|---|
| `exactMatch` | The external concept **is** the same rock-art concept (cupule ↔ cupule; negative hand ↔ hand stencil) | `skos:exactMatch` |
| `closeMatch` | Near-equivalent with a scope difference — a sign-type mapped to a generic shape/design element (circle-sign ↔ geometry "circle") | `skos:closeMatch` |
| `broadMatch` | The motif maps **up** to a broader external concept (a complex sign → AAT "symbols") | `skos:broadMatch` |
| `narrowMatch` | The motif maps **down** to a more specific external concept | `skos:narrowMatch` |
| `relatedMatch` | Associated but not hierarchically alignable | `skos:relatedMatch` |
| `represents` | An animal/figure **depiction** linked to the real-world thing it portrays | `crm:P138_represents` |
| *(blank)* | No external concept target; the `sic:` node is authoritative | — |