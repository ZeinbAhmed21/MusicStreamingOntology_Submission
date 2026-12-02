# Music Streaming Service Ontology

<p><img src="https://img.shields.io/badge/OWL-5A2CA0?style=flat-square&labelColor=2b2b2b" alt="OWL">
<img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-2D6A4F?style=flat-square&labelColor=2b2b2b" alt="Prot%C3%A9g%C3%A9">
<img src="https://img.shields.io/badge/Knowledge%20Representation-4b5563?style=flat-square&labelColor=2b2b2b" alt="Knowledge Representation"></p>

An OWL ontology for a music streaming service, built in Protégé for the **Knowledge Base Management** final project.

The model answers three questions: which songs belong to an artist, how genres relate to each other, and which playlists run longer than an hour.

## What's in the model

| Part | Count |
| --- | --- |
| Classes | 9 |
| Object properties | 10 |
| Data properties | 10 |
| Named individuals | 17 |

Sample individuals include the artists `AmrDiab` and `Sherine`, the songs `TamallyMaak`, `AhYaLeil`, `CairoNightsMix` and `LayaliSession`, the albums `Album01` and `Album02`, and the genres `Pop`, `ArabicPop` and `EgyptianPop`.

Two constraints are worth calling out:

- `PremiumListener` and `FreeListener` are **disjoint**: a listener is one or the other.
- `Artist` and `Listener` may **overlap**: the same person can make music and listen to it.

## Files

| File | What it is |
| --- | --- |
| `MusicStreamingOntology.owl` | The ontology itself, open it in Protégé |
| `MusicStreamingOntology_Report.pdf` | Project report: design, hierarchy and sample queries |
| `MusicStreamingOntologyDone_Documentation_AR.docx` | Arabic documentation |
| `CONTRIBUTORS.md` | Who built it |

## Open it

1. Install [Protégé](https://protege.stanford.edu/).
2. Open `MusicStreamingOntology.owl`.
3. Use the **Entities** tab to browse classes and properties, and the **Individuals** tab to see the sample data.
4. Run the DL queries from the report in the **DL Query** tab, for example listing every playlist longer than one hour.

## Team

Built with [Ibrahim Hamdy](https://github.com/Ibrahim-Al-Jid) for the Knowledge Base Management course.
