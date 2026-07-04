# signs-in-context

## Background

In *The First Signs*[^1], von Petzinger presented a taxonomy of 32 geometric signs she identified in her field research of Ice Age caves in Europe. von Petzinger's register, combined with sign dating, allow for an analysis of a sign's use across time and space. The data itself is not available openly. An extension to the *where* and *when* is *how* signs were used in the context of the figures.

A complementary project is [SignBase](https://www.signbase.org/)[^2], an open database of geometric signs used on mobile artifacts. Dutkiewicz et al classify using a 30-type taxonomy. (As of 2026, SignBase 2.0 includes a [51-type classification](https://www.signbase.org/export/signs/xlsx/).) The scope of SignBase is the European Upper Paleolithic, African Middle Stone Age, and selected sites in Asia. The database currently includes artifacts from the Aurignacian.

There is an opportunity to improve our understanding of sign use during the Upper Paleolithic by extending the work of von Petzinger and linking it to that of Dutkiewicz and other researchers.

Signs in Context is an open, queryable database of geometric signs used in Upper Paleolithic art along with animal and anthropomorphic figures they appeared alongside. Signs are anchored to a controlled vocabulary. Aspects of each sign occurrence as separated into observations and interpretations, each with a citable source. 

## Model and Sources
Signs and figures are both classified as motifs. Motifs are located within the 2D space of a panel or object, and the relation between signs and figures are recorded. Mobile object support is documented in the schema but will not be populated in the pilot. Portable object signs will be served by SignBase. 

[Data Dictionary](./docs/data-dictionary.md)

### FAIR compliance

Signs in Context is built to the [FAIR principles](https://www.go-fair.org/fair-principles/).

- Findable: every dataset version carries a persistent DOI (Harvard Dataverse / DataCite), indexed in DataCite Commons, OpenAIRE, and Google Dataset Search.
- Accessible: data and metadata are served over HTTPS in open formats (SQLite, CSV, and RDF/Turtle), with no authentication required.
- Interoperable: concepts are linked to shared vocabularies - Getty AAT, Wikidata, ICONCLASS, PeriodO, GeoNames, and the von Petzinger 32-sign typology - and exported as RDF, with a mapping toward CIDOC-CRM planned. 
- Reusable: data is licensed CC BY 4.0, metadata CC0, and code and schema MIT, and every record cites its own source and license.

The full mapping of each sub-principle with implemented-vs-planned status is documented in the [FAIR Implementation Profile](./docs/FAIR-implementation-profile.md).

## Example questions this dataset intends to address

- In Upper Paleolithic parietal art, how are geometric signs used in relation to each other and animal/anthropomorphic figures? 
- In the tectiform province, do signs appear more often with certain figures, are signs consistently used in a particular orientation to those figures, and are signs dated to the same time of composition as the nearby figures?

## Roadmap

### Version 0.1 - Pilot Phase

- Caves
  - Font-de-Gaume
  - Rouffignac
  - Combarelles
  - Bernifal
- Signs:
  - 50-100 total examples
  - From each cave, minimum one example of each geometric sign motif plus one animal or anthropomorphic figure in its context


### Version 1.0 - Core Tectiform Province

- Complete register of signs in the above mentioned caves along with every animal and anthropomorphic motif in their context.
- Signless panels are out of scope.

### Versions Beyond  

- Complete Dordogne
  - La Roque
  - Gabillou
- Necklace of La Dame de Saint-Germain-la-Rivière
- Complete Tectiform[^3]
  - Bara-Bahau Cave, Le Bugue
  - Bayol Cave, Gard
  - Cougnac Cave, Lot
  - Cournazac, Dordogne
  - Ganties-Montespan
  - Le Bison, Burgundy
  - Le Papetier, Lot
  - Les Eglises, Pyrénées
  - Les Fieux Cave, Lot
  - Mitrot, Gironde
  - Sainte-Eulalie Cave, Lot 
- Pentiform Caves 
- Northern Spain
- Outside Europe

## Footnotes

[^1]: Von Petzinger, G. (2016). The First Signs: Unlocking the Mysteries of the World's Oldest Symbols. New York: Atria Books (Simon & Schuster). ISBN 978-1-4767-8550-9.

[^2]: Dutkiewicz, E., Russo, G., Lee, S., & Bentz C., SignBase, a collection of geometric signs on mobile objects in the Paleolithic. Sci Data 7, 364 (2020). https://doi.org/10.1038/s41597-020-00704-x

[^3]: Von Petzinger, G. (2009). Making the Abstract Concrete: The Place of Geometric Signs in French Upper Paleolithic Parietal Art. MA thesis, Department of Anthropology, University of Victoria. Supervised by April Nowell. Open access via UVicSpace, permanent handle: http://hdl.handle.net/1828/1402