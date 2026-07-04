# FAIR Implementation Profile — *Signs in Context*

## Community description

| Field | Value |
|---|---|
| **Name of community** | *Signs in Context* |
| **Description** | Open, queryable database of Upper Paleolithic parietal geometric signs and the animal / anthropomorphic figures they co-occur with, scoped to the Dordogne tectiform province (Font-de-Gaume, Rouffignac, Combarelles, Bernifal). Complementary to SignBase, which covers portable-object signs. |
| **Supporting links** | GitHub repo · Harvard Dataverse deposit *(add URLs at deposit)* |
| **Research domain** | Digital archaeology / Paleolithic parietal art / Digital humanities |
| **Data steward** | Peter W. Setter — *TODO: add ORCID iD* |
| **Date of FIP creation** | 2026-07-01 |

## FAIR-enabling resources

| Principle | Question | Enabling resource (answer) | Status |
|---|---|---|---|
| **F1** | PID service for **metadata records** | DOI, minted via Harvard Dataverse (DataCite) | Implemented (on deposit) |
| **F1** | PID service for **datasets** | DOI, minted via Harvard Dataverse (DataCite) | Implemented (on deposit) |
| **F2** | Metadata schema(s) for findability | DataCite Metadata Schema + Dublin Core / DDI (Dataverse native); DCAT on export | Implemented / DCAT *Planned* |
| **F3** | Schema linking data PIDs ↔ metadata | DataCite record (links identifier ↔ metadata ↔ files) | *In Progress* |
| **F4** | Registry indexing **metadata records** | Harvard Dataverse; harvested into DataCite Commons, OpenAIRE, Google Dataset Search | Implemented (on deposit) |
| **F4** | Registry indexing **datasets** | Harvard Dataverse (as above) | Implemented (on deposit) |
| **A1.1** | Protocol for **metadata records** | HTTPS; OAI-PMH for harvesting | *In Progress* |
| **A1.1** | Protocol for **datasets** | HTTPS | Implemented |
| **A1.2** | Auth/authz for **metadata records** | Not applicable — open access, no authentication required | Implemented |
| **A1.2** | Auth/authz for **datasets** | Not applicable — open access, no authentication required | Implemented |
| **A2** | Metadata preservation policy | Harvard Dataverse preservation policy; metadata retained via tombstone if data withdrawn *TODO: verify current policy* | Implemented (on deposit) |
| **I1** | KR language for **metadata records** | RDF / JSON-LD (Dataverse export) | Implemented (on deposit) |
| **I1** | KR language for **datasets** | **RDF (Turtle)** as the knowledge-representation export; SQLite / CSV / JSON as distribution formats | *In Progress* |
| **I2** | Vocabularies annotating **metadata records** | Getty AAT for subject terms where applicable | *In Progress* (minimal at pilot) |
| **I2** | Vocabularies encoding **datasets** | Getty AAT (sign motif/material types), Wikidata (animal motif to species), ICONCLASS (animal motif to artistic representation), PeriodO (periods), GeoNames (places), von Petzinger 32-sign typology | *In Progress*; typology-as-**SKOS** *Planned* |
| **I3** | Semantic model for **metadata records** | DataCite / DDI / Dublin Core | *In Progress* |
| **I3** | Semantic model for **datasets** | Custom relational schema (`signs_in_context_schema`, published data dictionary); RDF export mapped toward **CIDOC-CRM** | Schema *Implemented*; CIDOC-CRM mapping *Planned* |
| **R1.1** | License for **metadata records** | CC0 (maximises harvestability; DataCite default) | *In Progress* |
| **R1.1** | License for **datasets** | **CC BY 4.0** for data; code + schema under MIT in repo `LICENSE` | Implemented |
| **R1.2** | Provenance model for **metadata records** | DataCite provenance fields; PROV-O alignment | DataCite *Implemented (on deposit)*; PROV-O *Planned* |
| **R1.2** | Provenance model for **datasets** | Per-record `source_id` + license fields; PROV-O / CIDOC-CRM provenance on RDF export | Per-record *Implemented*; ontology alignment *Planned* |
| **R1.3** | Community + domain standards | Digital-archaeology / open-heritage community. Standards: Open Context, ADS *Guides to Good Practice*, CIDOC-CRM, CAA, Code4Lib | Reference |
