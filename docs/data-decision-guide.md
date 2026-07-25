# Signs in Context Data Decision Guide

## Controlled-Vocabulary Crosswalk

### URI Relation Mapping 

| Value | Use when | RDF export |
|---|---|---|
| `exactMatch` | The external concept **is** the same rock-art concept | `skos:exactMatch` |
| `closeMatch` | Near-equivalent with a scope difference — a sign-type mapped to a generic shape/design element | `skos:closeMatch` |
| `broadMatch` | The motif maps **up** to a broader external concept | `skos:broadMatch` |
| `narrowMatch` | The motif maps **down** to a more specific external concept | `skos:narrowMatch` |
| `relatedMatch` | Associated but not hierarchically alignable | `skos:relatedMatch` |
| `represents` | An animal/figure **depiction** linked to the real-world thing it portrays | `crm:P138_represents` |
| *(blank)* | No external concept target; the `sic:` node is authoritative | — |

### Rules:

* Signs
  * `exactMatch` for same concept: cupule = cupule; negative hand = hand stencil
  * `closeMatch` for all others: circle-sign <-> geometry "circle"
* Animal Figures
  * Wikidata: Figures `represents` species or genus
  * ICONCLASs
    * Use 25F
    * `closeMatch` if the same species: ibex <-> ibex; red deer <-> stag
    * `broadMatch` if the same genus or broader category: cave bear <->  bear
