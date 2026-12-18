# The Archaeologist's Workbench

A recurring insert series for THE NAME. Each instrument is usable independently of software. The digital mode describes a proposed workflow, not a verified ALEX command or API.

## Progressive construction

| Chapter | Instrument | Reader builds |
|---|---|---|
| I | Witness card | Source registry |
| II | Independent witness | Cross-source comparison |
| III | Claim separation | Claim ledger |
| IV | Identity collision | Referent registry |
| V | Invocation versus authority | Relational graph |
| VI | Missing letters | Loss-aware transcription |
| VII | Fourteen | Pattern test and null model |
| VIII | Root and offspring | Typed relationship graph |
| IX | Opening and closing | Translation comparison |
| X | House and city | Intertextual map |
| XI | Thirteenth cup | Hypothesis quarantine |
| XII | Gathering | Independent corroboration |
| XIII | River | Transformation and invariant ledger |
| XIV | Name above every name | Reproducible research packet |

## Workbench 01 — The witness card

Do not begin with a conclusion. Begin with an object.

Record: witness ID; object description; repository or collection; shelfmark or stable locator; date and dating basis; language and script; exact observed text; transcription; normalization; translation; interpretation; unresolved questions.

Never overwrite an observation with a correction to its interpretation. Add a new version with a reason.

### Paper mode

Draw seven boxes: object, image, transcription, normalization, translation, interpretation, claim. Link each box to the one that supports it. An empty box is permitted.

### Digital mode

Create a directory containing witnesses/, transcriptions/, translations/, claims/, and tests/. Use stable IDs in UTF-8 Markdown or JSON. Preserve source locators and hashes of locally held source files where practical. A hash checks byte identity, not historical authenticity.

Example witness ID: W-001. Example claim ID: C-001. Record which witness supports the claim, what transformation connects them, and what would count against it.

### Trial

Compare Numbers 13:16 and Nehemiah 8:17. Record the two written name forms separately. Record the proposed common referent as a distinct claim supported by the narrative identifiers. Do not infer identical pronunciation from shared identity.

### Existing ALEX

Research authority: https://github.com/the-static-collective/ALEX.2

The paper and minimal digital workflows are editorial adaptations of its provenance-first approach. Exact integration with existing runtime modules must be checked against their source before publishing executable instructions.

## Design covenant

The reader must be able to disagree with the book using the instruments supplied by the book. Every insert must expose uncertainty, retain failed tests, and distinguish independent witnesses from copies of the same witness. No paid service or internet connection is required for paper mode.
