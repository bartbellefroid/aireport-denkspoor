# AI Report Denkspoor

Interactieve lijnenkaart van AI-begrippen die langskomen bij [AI Report](https://hub.aireport.nl): de podcast, nieuwsbrieven, artikelen en masterclasses. Zusje van [AI-denkspoor](https://github.com/bartbellefroid/AI-denkspoor) en [crypto-denkspoor](https://github.com/bartbellefroid/crypto-denkspoor).

Veertig stations op vijf lijnen:

- **Modellen & techniek**: scaling laws, The Bitter Lesson, Moore's Law, context window, test-time compute, chain of thought, distillatie, open gewichten, RAG, MCP, wereldmodel
- **Kunnen & meten**: de definitie van AGI, jagged frontier, hallucinaties, ARC-AGI, Humanity's Last Exam, de fysieke Turingtest, AI en de Riemann-hypothese
- **Werk & gebruik**: vibe coding, agents en computer use, prompt injection, Jevons-paradox, verdwijnende instapbanen, AI als vriend, humanoïde robots
- **Risico & veiligheid**: alignment, ontsnappen uit de testomgeving, sycofantie, deepfakes, AI-slop, p(doom), singulariteit, AI en de versleuteling van het internet
- **Markt & geopolitiek**: AI-bubbel, het DeepSeek-moment, exportbeperkingen op chips, ASML als troef, AI-soevereiniteit, de AI Act, stroomverbruik

Per station: de kern, een beeld, waar het bij AI Report langskwam (met directe links, bij de podcast op het juiste tijdstip) en een denkvraag voor wie GenAI-chatassistenten bouwt.

## Gebruik

Zelfde werking als de andere denksporen: stations lezen, Denkspoor Radio (voorlezen met de browserstem), voortgang en notities per station, en een export voor NotebookLM ([`aireport-denkspoor.md`](aireport-denkspoor.md)). De links naar hub.aireport.nl werken als je bent ingelogd bij AI Report.

## Bestanden

| Bestand | Inhoud |
|---|---|
| `index.html` | De pagina. Werkt los (GitHub Pages) en als Claude-artifact. |
| `data/theories.json` | Alle 40 stations, met per bron soort, titel, datum, tijdstip, spreker en link. |
| `data/meta.json` | Laatst verwerkte aflevering. |
| `aireport-denkspoor.md` | Alle stations als bron voor NotebookLM. |

## Bron en status

Opgebouwd per begrip: elk begrip is opgezocht in het archief van AI Report (t/m de aflevering van 3 december 2026). De zoekfunctie geeft per treffer alleen een kort fragment, dus de context bij elk station is nog niet nagelezen in het volledige stuk. Beschrijvingen geven weer wat er in een bron stond; de makers van AI Report spreken hier niet zelf.

Persoonlijk leerproject, geen officiële uitgave van AI Report.
