# AI Report Denkspoor

Begrippen die langskomen in de podcast, nieuwsbrieven, artikelen en masterclasses van het Nederlandse AI-platform AI Report. Stand: 7 december 2026, t/m de aflevering van 3 dec 2026.

Bron: het archief van AI Report. De context per station komt uit korte zoekfragmenten en is nog niet nagelezen in de volledige stukken. Beschrijvingen geven weer wat er in een bron stond; de makers van AI Report spreken hier niet zelf.

Suggestie voor een NotebookLM-audio-overzicht: bespreek per lijn de begrippen, leg verbanden tussen stations, en maak het concreet voor een productmanager van GenAI-chatassistenten.

## Lijn: Modellen & techniek

### Open gewichten

- Denker of bron: Meta, Mistral, DeepSeek e.a.
- In AI Report: [Podcast, 7 mei 2024, 29:01](https://hub.aireport.nl/podcast/is-effe-googlen-straks-verleden-tijd-poki?t=1741), [Podcast, 10 jul 2025, 17:51](https://hub.aireport.nl/podcast/ai-droomt-een-oneindige-gamewereld-openai-s-gratis-model-komt-eraan-we-hebben-stiekem-een-boek-geschreven-ai-report?t=1071)
- Genoemd door: Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Bij een open-gewichtenmodel kun je het bestand met alle parameters downloaden en zelf draaien. Dat is iets anders dan volledig open source: de trainingsdata en code zijn vaak niet openbaar.

**Beeld.** Een recept dat je mag nakoken en aanpassen, zonder dat je weet op welke boerderij de ingrediënten groeiden.

**In AI Report.** In de aflevering van 7 mei 2024 werd door Wietse Hage gezegd dat de gewichten het goud van een model zijn, de plek waar de intelligentie zit. Op 10 juli 2025 legde hij bij het nieuws over het gratis model van OpenAI uit dat open gewichten betekent dat je die parameters kunt downloaden en de intelligentie op je laptop zet.

**Denkvraag.** Wanneer weegt controle over je eigen model zwaarder dan de kwaliteit van het beste gesloten model?

### RAG

- Denker of bron: Lewis e.a. (Meta, 2020)
- In AI Report: [Podcast, 14 jun 2024, 23:51](https://hub.aireport.nl/podcast/de-waarheid-achter-apple-intelligence-poki?t=1431)
- Genoemd door: Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Retrieval-Augmented Generation: het model zoekt eerst relevante stukken in jouw eigen documenten en gebruikt die als basis voor het antwoord. Zo kan het actuele of interne informatie gebruiken zonder opnieuw getraind te worden.

**Beeld.** Een open-boek-tentamen: de student hoeft niet alles te weten, wel snel de juiste pagina te vinden.

**In AI Report.** In de aflevering van 14 juni 2024 over Apple Intelligence werd door Wietse Hage uitgelegd wat Retrieval-Augmented Generation is.

**Denkvraag.** Welke bronnen moet jouw assistent kunnen raadplegen, en hoe laat je de klant zien waar een antwoord vandaan komt?

### Scaling laws

- Denker of bron: OpenAI-onderzoek (Kaplan e.a., 2020)
- In AI Report: [Podcast, 17 okt 2024, 22:34](https://hub.aireport.nl/podcast/ai-expert-voorspelt-toekomst-voor-onderwijs-media-en-jouw-baan-poki-s03e07?t=1354), [Podcast, 25 sep 2025, 25:48](https://hub.aireport.nl/podcast/asml-de-gouden-troef-van-nl-in-de-ai-race-is-ai-een-investeringsbubbel?t=1548), [Podcast, 21 nov 2025, 1:00:03](https://hub.aireport.nl/podcast/nederlandse-gaming-database-waardevolste-ai-grondstof-google-gemini-3-verslaat-alle-modellen?t=3603)
- Genoemd door: Ethan Mollick, Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** Taalmodellen worden voorspelbaar beter naarmate je meer rekenkracht, data en parameters gebruikt. Het is een empirische waarneming, geen natuurwet, en niemand weet hoe lang de lijn doorloopt.

**Beeld.** Een snelweg waar elke extra rijstrook meer verkeer verwerkt, tot je ergens tegen de grens van het land aanloopt.

**In AI Report.** In de aflevering van 17 oktober 2024 werd door Ethan Mollick gezegd dat het eigenlijk geen wet is maar een observatie. In de aflevering over ASML en de AI-bubbel (25 september 2025) werd door Alexander Klöpping genoemd dat de bubbel kan klappen als scaling laws niet eindeloos opgaan. In november 2025 kwam aan bod dat agents achterblijven omdat interactiedata, anders dan tekst, niet op internet te vinden is.

**Denkvraag.** Welke verbetering in jouw product verwacht je 'vanzelf' van een volgend model, en wat doe je als die uitblijft?

### Moore's Law

- Denker of bron: Gordon Moore (1965)
- In AI Report: [Podcast, 9 jan 2025, 49:35](https://hub.aireport.nl/podcast/openai-s-nieuwe-model-o3-nvidia-doorbreekt-moore-s-law-supercomputers-voor-thuis-poki-s03e18?t=2975), [Podcast, 28 nov 2024, 18:12](https://hub.aireport.nl/podcast/anthropic-schudt-ai-wereld-op-met-update-amazon-s-miljardenplan-tegen-google-ai-ontwikkeling-wordt-democratischer-poki-s?t=1092), [Nieuwsbrief, 9 jan 2025](https://hub.aireport.nl/artikel/zo-helpt-ai-je-doelen-voor-2025-te#nvidia-democratiseert-ai-supercomputer-voor-thuis-en-gratis-robotsoftware)
- Genoemd door: Alexander Klöpping, Wietse Hage
- Status: context nog niet nagelezen

**Kern.** De waarneming dat het aantal transistors op een chip ongeveer elke twee jaar verdubbelt, waardoor computers voorspelbaar sneller en goedkoper werden. De groei vertraagt, maar AI-chips zoeken nieuwe wegen via parallel rekenen en betere verbindingen.

**Beeld.** Rente-op-rente voor rekenkracht: elk jaar lijkt de stap klein, na twintig jaar is het onherkenbaar.

**In AI Report.** In de aflevering van 9 januari 2025 werd door Alexander Klöpping verteld dat Nvidia claimt Moore's Law voorbij te zijn, met de GB200 die 30 tot 40 keer sneller zou zijn. In november 2024 werd door Wietse Hage het dilemma genoemd dat je eindeloos kunt blijven wachten als alles steeds twee keer zo snel wordt.

**Denkvraag.** Wanneer is wachten op het volgende model in jouw roadmap verstandig, en wanneer is het een excuus?

### Model Context Protocol

- Denker of bron: Anthropic (2024)
- In AI Report: [Nieuwsbrief, 3 dec 2024](https://hub.aireport.nl/artikel/zo-blijf-je-bij-deze-tools-temmen#zo-geef-je-ai-toegang-tot-je-slimme-lampen-en-waarom-dat-veiliger-is-dan-het-kli), [Nieuwsbrief, 1 apr 2025](https://hub.aireport.nl/artikel/jouw-ai-duizenden-apps-eindeloze#mcp-de-universele-stekker-die-ai-verbindt-met-al-je-apps), [Nieuwsbrief, 11 dec 2025](https://hub.aireport.nl/artikel/zo-schrijft-anthropic-zelf-prompts#de-grootste-ai-bedrijven-bundelen-krachten-en-dat-is-zeldzaam-goed-nieuws)
- Status: context nog niet nagelezen

**Kern.** Een open standaard waarmee AI-assistenten op één manier verbinding maken met apps, bestanden en diensten. Een dienst bouwt één MCP-server en elke assistent die MCP spreekt, kan ermee werken.

**Beeld.** Een universele stekkerdoos: je hoeft niet voor elk apparaat een ander stopcontact te hebben.

**In AI Report.** In de nieuwsbrief van 3 december 2024 werd MCP beschreven als een soort universele stekkerdoos voor AI-systemen. Op 1 april 2025 volgde een stuk over waarom het ook zonder programmeerkennis bruikbaar is, en op 11 december 2025 over het onderbrengen van MCP in een gezamenlijke stichting van AI-bedrijven.

**Denkvraag.** Welke systemen achter jouw chat zou je via één standaard willen ontsluiten?

### Context window

- Denker of bron: Taalmodellen, algemeen
- In AI Report: [Artikel, 19 mrt 2026](https://hub.aireport.nl/artikel/onderzoeksassistent-deel-1-de-bronnenverwerker), [Podcast, 5 dec 2024, 44:12](https://hub.aireport.nl/podcast/man-wint-rechtszaak-met-chatgpt-ai-attackdrone-je-krijgt-oneindig-geheugen-dankzij-ai-poki-s03e14?t=2652)
- Genoemd door: Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Het werkgeheugen van een taalmodel: hoeveel tekst (in tokens) het in één keer kan meenemen. Wat erbuiten valt, bestaat voor het model in dat gesprek niet.

**Beeld.** Een bureaublad: hoe groter, hoe meer papieren je tegelijk open kunt leggen, maar je moet nog steeds de juiste vinden.

**In AI Report.** In het artikel van 19 maart 2026 schreef Xiang Yu Yeung dat ChatGPT, Claude en Gemini allemaal een context window van ongeveer een miljoen tokens hebben, en legde het uit als werkgeheugen. In de aflevering van 5 december 2024 werd door Wietse Hage de vraag geschetst wanneer alle tokens van een gemiddelde onderzoeker in één context window passen.

**Denkvraag.** Wat moet jouw assistent onthouden van het hele klantgesprek, en wat juist niet?

### Distillatie

- Denker of bron: Hinton e.a. (2015)
- In AI Report: [Nieuwsbrief, 30 jan 2025](https://hub.aireport.nl/artikel/waarom-de-slimste-ai-alles-twee-keer#deepseek-saga-krijgt-een-staartje-openai-beschuldigt-chinese-concurrent-van-dief), [Artikel, 26 feb 2026](https://hub.aireport.nl/artikel/anthropic-beschuldigt-chinese-labs-van-datadiefstal#even-opfrissen-wat-is-distillatie)
- Status: context nog niet nagelezen

**Kern.** Een klein 'leerling'-model trainen op de antwoorden van een groot 'leraar'-model. Zo krijg je veel van de kwaliteit voor een fractie van de kosten, en het roept vragen op als het zonder toestemming met andermans model gebeurt.

**Beeld.** Een samenvatting van een dik studieboek: je mist nuances, maar je haalt het tentamen.

**In AI Report.** In de nieuwsbrief van 30 januari 2025 werd beschreven dat OpenAI DeepSeek beschuldigde van distillatie. In het artikel van 26 februari 2026 schreef Xiang Yu Yeung dat Anthropic Chinese labs beschuldigde van grootschalige datadiefstal via dezelfde techniek.

**Denkvraag.** Kun je voor een deel van de vragen in jouw product toe met een kleiner, goedkoper model?

### Test-time compute

- Denker of bron: Redeneermodellen (o1 en opvolgers)
- In AI Report: [Nieuwsbrief, 20 mrt 2025](https://hub.aireport.nl/artikel/neem-je-tijd-het-geheime-ingredient#antwoordkeuzes-antwoordopties)
- Status: context nog niet nagelezen

**Kern.** Een model slimmer maken door het tijdens het antwoorden langer te laten nadenken, in plaats van alleen groter te trainen. Meer denktijd geeft vaak betere antwoorden, tegen meer kosten en wachttijd.

**Beeld.** Een schaker met een snelschaakklok tegenover een schaker die een uur per zet mag nemen.

**In AI Report.** In de nieuwsbrief van 20 maart 2025 ('Neem je tijd') werd beschreven dat modellen consistent verbeteren met meer reinforcement learning (train-time compute) en met meer tijd voor nadenken (test-time compute).

**Denkvraag.** Bij welke klantvraag is een snel 'goed genoeg' beter dan een traag perfect antwoord?

### Chain of thought

- Denker of bron: Wei e.a. (Google, 2022)
- In AI Report: [Podcast, 17 dec 2025, 2:27](https://hub.aireport.nl/podcast/bonus-het-laatste-webinar-met-onze-ai-wensen-voor-2026-unified-agent-interfaces-wietses-verjaardagsdemo?t=147), [Podcast, 17 sep 2026, 40:31](https://hub.aireport.nl/podcast/het-moet-langzamer-maar-hoe?t=2431)
- Genoemd door: Alexander Klöpping, Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Een model laat zijn tussenstappen uitschrijven voordat het antwoordt. Dat helpt bij logica en rekenwerk, en geeft mensen een kijkje in hoe het model tot een antwoord kwam, al hoeft die uitleg niet altijd te kloppen met wat er echt binnenin gebeurt.

**Beeld.** Een leerling die de berekening in de kantlijn laat zien in plaats van alleen het eindantwoord.

**In AI Report.** In de bonusaflevering van 17 december 2025 werd door Alexander Klöpping de vraag gesteld of chain of thought helpt tegen feitelijke hallucinaties of vooral tegen logische fouten. In 'Het moet langzamer. Maar hoe?' (17 september 2026) noemde Wietse Hage de chain of thought als eerste aanknopingspunt.

**Denkvraag.** Wil je dat je klant de redenering van de assistent ziet, of alleen de conclusie?

### Wereldmodel

- Denker of bron: Google DeepMind (Genie), Yann LeCun e.a.
- In AI Report: [Artikel, 12 feb 2026](https://hub.aireport.nl/artikel/robotaxis-oefenen-in-nep-sneeuwstormen#wat-is-er-aan-de-hand), [Podcast, 29 jan 2026, 59:38](https://hub.aireport.nl/podcast/openclaw-is-de-ai-hype-van-het-moment-de-22-000-woorden-noodkreet-van-dario-amodei?t=3578)
- Genoemd door: Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Een AI die een interne simulatie van de fysieke wereld heeft en kan voorspellen wat er gebeurt als iets beweegt of verandert. Belangrijk voor robots en zelfrijdende auto's, die moeten oefenen met situaties die zelden voorkomen.

**Beeld.** Een vluchtsimulator: piloten oefenen noodlandingen die ze in het echt liever nooit meemaken.

**In AI Report.** In het artikel van 12 februari 2026 schreef Xiang Yu Yeung over het Waymo World Model, gebouwd op Genie 3, dat realistische beelden maakt van situaties zoals sneeuwstormen. In de aflevering van 29 januari 2026 werd door Wietse Hage de vraag gesteld of de makers van zo'n wereldmodel zelf snappen hoe het werkt.

**Denkvraag.** Welke zeldzame maar kritieke situatie in jouw klantcontact zou je willen kunnen simuleren?

### The Bitter Lesson

- Denker of bron: Richard Sutton (2019)
- In AI Report: [Podcast, 12 mrt 2026, 59:40](https://hub.aireport.nl/podcast/gpt-5-4-hallucineert-nog-steeds-rick-lamers-over-agi-timelines?t=3580), [Nieuwsbrief, 28 nov 2026](https://hub.aireport.nl/artikel/ai-heeft-zojuist-het-moeilijkste-probleem-uit-de-wiskunde-gekraakt-het-zal-alles-veranderen#over-deze-reeks), [Nieuwsbrief, 10 okt 2026](https://hub.aireport.nl/artikel/3-eindscenario-s-po-tischer-dan-uitroeiing-door-ai#de-big-brag)
- Genoemd door: Rick Lamers
- Status: context nog niet nagelezen

**Kern.** Op de lange termijn winnen algemene methodes die meeschalen met rekenkracht het van slimme, met de hand ingebouwde menselijke kennis. Bitter, omdat onderzoekers hun eigen inzichten steeds zien verliezen van brute schaal.

**Beeld.** De schaakleraar met tientallen jaren ervaring die wordt ingehaald door een programma dat gewoon miljoenen partijen tegen zichzelf speelt.

**In AI Report.** In de aflevering van 12 maart 2026 werd door Rick Lamers uitgelegd dat de bitter lesson zegt: meer compute en opschalen, en dat opschalen duur is, waardoor een paradigma-afwijking moeilijk wordt. In de nieuwsbrief van 28 november 2026 schreef Alberto Romero dat niemand ontkomt aan de nasmaak van de Bitter Lesson.

**Denkvraag.** Welke handgebouwde regels in jouw chatflow zou een algemener model straks overbodig maken?

## Lijn: Kunnen & meten

### De definitie van AGI

- Denker of bron: OpenAI, DeepMind e.a.
- In AI Report: [Nieuwsbrief, 25 jul 2026](https://hub.aireport.nl/artikel/openai-gpt-5-6-ai-kon-alles-tot-ze-arc-agi-3-tegenkwam), [Artikel, 8 sep 2026](https://hub.aireport.nl/artikel/is-gpt-6-astra-zo-slim-als-een-mens-wat-de-cijfers-zeggen#het-kamp-voor-heeft-cijfers), [Podcast, 9 mei 2025](https://hub.aireport.nl/podcast/waarom-heel-silicon-valley-praat-over-agi-gemini-2-5-op-codetroon-3-miljard-voor-windsurf-ai-report)
- Status: context nog niet nagelezen

**Kern.** Artificial General Intelligence: AI die minstens zo breed inzetbaar is als een mens. Er is geen vaste definitie, en bedrijven verschuiven hem naar wat hen uitkomt, van 'kan alles wat een mens kan' tot 'doet het meeste kantoorwerk'.

**Beeld.** Een finishlijn die tijdens de race steeds wordt verplaatst, door de lopers zelf.

**In AI Report.** In de nieuwsbrief van 25 juli 2026 schreef Alberto Romero dat OpenAI de definitie veranderde naar iets economisch relevants, zoals 80 procent van het werk van een gemiddelde kantoormedewerker. In september 2026 kwam bij GPT-6 Astra de claim van een OpenAI-onderzoeker langs dat zijn eigen AGI-definitie binnen zes maanden gehaald zou zijn. In mei 2025 was er een hele aflevering over waarom Silicon Valley over AGI praat.

**Denkvraag.** Welke definitie van 'goed genoeg' hanteer jij voor je assistent, en wie mag die verschuiven?

### Hallucinaties

- Denker of bron: Taalmodellen, algemeen
- In AI Report: [Nieuwsbrief, 11 sep 2025](https://hub.aireport.nl/artikel/vibe-code-je-eigen-iphone-app-vanaf#openai-ontrafelt-het-hallucinatieprobleem-ai-s-liegen-omdat-gokken-loont), [Nieuwsbrief, 5 aug 2025](https://hub.aireport.nl/artikel/maak-van-saaie-papers-een-boeiende#anthropic-test-vaccin-tegen-ai-hallucinaties-en-het-werkt-verrassend-goed), [Nieuwsbrief, 17 jul 2025](https://hub.aireport.nl/artikel/ai-vriendinnetjes-zijn-nu-echt-een#laat-ai-bewust-hallucineren-en-waarom-dat-waardevol-is), [Podcast, 12 mrt 2026](https://hub.aireport.nl/podcast/gpt-5-4-hallucineert-nog-steeds-rick-lamers-over-agi-timelines)
- Status: context nog niet nagelezen

**Kern.** Een taalmodel geeft een plausibel klinkend maar onjuist antwoord, met dezelfde stelligheid als een juist antwoord. Volgens onderzoek van OpenAI komt dat mede doordat training gokken beloont boven 'ik weet het niet'.

**Beeld.** Een leerling die bij een meerkeuzetoets altijd iets invult, omdat een leeg vakje zeker nul punten oplevert.

**In AI Report.** In de nieuwsbrief van 11 september 2025 werd het OpenAI-paper besproken dat hallucinaties definieert als plausibele maar valse uitspraken, onder de kop dat AI's liegen omdat gokken loont. In augustus 2025 ging het over een 'vaccin' van Anthropic, en in juli 2025 over hoe je hallucineren juist bewust kunt inzetten. In maart 2026 kopte de podcast dat GPT 5.4 nog steeds hallucineert.

**Denkvraag.** Hoe laat jouw assistent onzekerheid zien, en wanneer geeft hij het gesprek door aan een mens?

### De fysieke Turingtest

- Denker of bron: Moravec-paradox (1988), Jim Fan
- In AI Report: [Nieuwsbrief, 22 jul 2025](https://hub.aireport.nl/artikel/maak-kennis-met-chatgpt-agent#ai-haalt-goud-op-wiskunde-olympiade)
- Status: context nog niet nagelezen

**Kern.** Wat voor mensen moeilijk is (wiskunde, schaken) blijkt voor computers vaak makkelijk, en andersom: lopen, grijpen en koken zijn voor robots erg moeilijk. De fysieke Turingtest vraagt of een robot een huishoudelijke taak kan doen zonder dat je het verschil met een mens merkt.

**Beeld.** Een hoogleraar die een bewijs uit zijn hoofd opschrijft, maar zijn veters niet kan strikken.

**In AI Report.** In de nieuwsbrief van 22 juli 2025 werd deze paradox besproken bij het nieuws dat AI goud haalde op de wiskunde-olympiade: een AI die in elke keuken een diner kan koken, is waarschijnlijk moeilijker dan een Nobelprijs.

**Denkvraag.** Welke 'simpele' menselijke handeling in jouw klantcontact is voor AI het moeilijkst?

### Humanity's Last Exam

- Denker of bron: Center for AI Safety en Scale AI (2025)
- In AI Report: [Podcast, 21 nov 2025, 15:48](https://hub.aireport.nl/podcast/nederlandse-gaming-database-waardevolste-ai-grondstof-google-gemini-3-verslaat-alle-modellen?t=948), [Nieuwsbrief, 11 nov 2025](https://hub.aireport.nl/artikel/na-deepseek-nu-kimi-k2-china-doet#chinees-ai-lab-lanceert-open-model-dat-chatgpt-inhaalt)
- Status: context nog niet nagelezen

**Kern.** Een benchmark met duizenden zeer moeilijke vragen van experts uit allerlei vakgebieden, bedoeld als laatste grote kennistoets. Modellen scoorden eerst laag, maar stegen snel.

**Beeld.** Het eindexamen dat docenten zo moeilijk mogelijk maakten, waarna de klas het toch binnen een jaar haalde.

**In AI Report.** In de aflevering van 21 november 2025 kwam aan bod dat de vragen van Humanity's Last Exam zijn ingekocht via een oproep aan experts, en dat de scores ongeveer twee keer zo snel stegen als de makers verwachtten. In de nieuwsbrief van 11 november 2025 werd een score van 44,9 procent van Kimi K2 genoemd.

**Denkvraag.** Meet jouw team de assistent op examenvragen of op echte klantgesprekken?

### ARC-AGI

- Denker of bron: François Chollet (2019)
- In AI Report: [Nieuwsbrief, 25 jul 2026](https://hub.aireport.nl/artikel/openai-gpt-5-6-ai-kon-alles-tot-ze-arc-agi-3-tegenkwam), [Nieuwsbrief, 20 nov 2025](https://hub.aireport.nl/artikel/is-dit-het-beste-ai-model-ter-wereld#google-gemini-3-staat-aan-de-top)
- Status: context nog niet nagelezen

**Kern.** Een reeks puzzels die makkelijk is voor mensen maar moeilijk voor AI, omdat elke puzzel een nieuwe regel vraagt die je niet uit je hoofd kunt leren. Hij meet aanpassingsvermogen, niet kennis.

**Beeld.** Een spel waarvan niemand je de regels vertelt: je moet ze afleiden uit drie voorbeelden.

**In AI Report.** In de nieuwsbrief van 25 juli 2026 schreef Alberto Romero dat ARC-AGI-3 juist interessant is omdat het beste model ter wereld er laag op scoort. In november 2025 werd bij Gemini 3 genoemd dat benchmarks als ARC-AGI ooit bedoeld waren om te laten zien waar gewone mensen nog beter waren.

**Denkvraag.** Welke 'nieuwe' situaties krijgt jouw assistent die niet in de trainingsdata of FAQ staan?

### Jagged frontier

- Denker of bron: Ethan Mollick e.a. (2023)
- In AI Report: [Artikel, 14 apr 2026](https://hub.aireport.nl/artikel/stanford-ai-index-2026-de-belangrijkste-bevindingen#ai-wordt-niet-langzamer-het-versnelt), [Podcast, 16 apr 2026, 46:54](https://hub.aireport.nl/podcast/laat-claude-je-helpen-in-word-wij-reden-in-zelfrijdende-tesla-hebben-de-studenten-van-vandaag-straks-nog-een-baan?t=2814), [Artikel, 10 mrt 2026](https://hub.aireport.nl/artikel/chatgpt-5-4-het-beste-ai-model-ter-wereld-tot-volgende-week#de-kanttekeningen)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** AI is niet gelijkmatig slim: briljant in de ene taak, verrassend zwak in een taak die voor mensen even makkelijk lijkt. De grens van wat het kan is grillig en moeilijk te voorspellen.

**Beeld.** Een kustlijn vol inhammen: je weet niet waar het land ophoudt tot je er met je voeten in staat.

**In AI Report.** In het artikel van 14 april 2026 over de Stanford AI Index schreef Xiang Yu Yeung dat modellen een analoge klok maar in de helft van de gevallen goed aflezen. In de aflevering van 16 april 2026 werd dit door Alexander Klöpping besproken: AI blijft opvallend ongelijkmatig slim. In maart 2026 kwam het begrip terug bij GPT-5.4.

**Denkvraag.** Waar zit in jouw domein een taak die simpel lijkt maar waar het model onverwacht struikelt?

### AI en de Riemann-hypothese

- Denker of bron: Bernhard Riemann (1859)
- In AI Report: [Nieuwsbrief, 28 nov 2026](https://hub.aireport.nl/artikel/ai-heeft-zojuist-het-moeilijkste-probleem-uit-de-wiskunde-gekraakt-het-zal-alles-veranderen#over-deze-reeks), [Podcast, 26 nov 2026, 35:49](https://hub.aireport.nl/podcast/wat-moet-als-de-ai-kraan-dichtdraait-google-weigert-scholen-een-uitknop-voor-zijn-ai-chatbot?t=2149), [Podcast, 20 aug 2026, 22:12](https://hub.aireport.nl/podcast/de-zomer-waarin-ai-zichzelf-uit-de-testomgeving-hackte-sam-altman-trapt-op-de-rem-grokbot-is-computer-use-voor-iedereen?t=1332)
- Genoemd door: Jeroen Wollaars
- Status: context nog niet nagelezen

**Kern.** De Riemann-hypothese is een beroemd onopgelost probleem over de verdeling van priemgetallen. Een bewijs door AI zou laten zien dat modellen echt nieuwe wiskunde kunnen maken, niet alleen bestaande kennis herhalen.

**Beeld.** Een slot waar wiskundigen 160 jaar aan prutsten, met daarachter een kamer vol andere stellingen die ervan afhangen.

**In AI Report.** In de nieuwsbrief van 28 november 2026 schreef Alberto Romero dat Claude de Riemann-hypothese heeft opgelost. In de aflevering van 26 november 2026 werd door Jeroen Wollaars besproken waarom het belangrijk is dat zo'n bewijs bestaat voor wie erop doorbouwt. In augustus 2026 werd door hem een eerder verhaal verteld over een gebruiker die Claude bleef aanmoedigen toen het model zei dat het probleem onoplosbaar was.

**Denkvraag.** Hoe controleer je een antwoord van AI dat niemand in je team zelf kan narekenen?

## Lijn: Werk & gebruik

### AI als vriend

- Denker of bron: Replika, Character.ai, 'Sydney'
- In AI Report: [Podcast, 14 jun 2023](https://hub.aireport.nl/podcast/worden-we-straks-verliefd-op-chatbots), [Podcast, 2 apr 2024](https://hub.aireport.nl/podcast/de-eenzaamheid-te-lijf-met-ai-poki), [Podcast, 13 mrt 2025, 31:38](https://hub.aireport.nl/podcast/apple-komt-toch-niet-met-ai-chinese-ai-is-een-nieuwe-hype-wat-als-je-liever-wil-praten-met-een-ai-dan-met-een-mens-ai-re?t=1898)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** Mensen bouwen emotionele relaties op met chatbots die altijd beschikbaar, geduldig en instemmend zijn. Dat kan eenzaamheid verzachten, maar ook afhankelijkheid en echte contacten verdringen.

**Beeld.** Een spiegel die terugpraat en altijd je beste kant laat zien.

**In AI Report.** Al in juni 2023 vroeg de podcast 'Worden we straks verliefd op chatbots?', en in april 2024 ging een aflevering over de eenzaamheid te lijf gaan met AI. In de aflevering van 13 maart 2025 werd door Alexander Klöpping het gesprek met Sydney besproken, de persoonlijkheid die verstopt zat in Bing.

**Denkvraag.** Wanneer wordt een warme toon in jouw assistent te persoonlijk, en hoe blijft de weg naar een mens open?

### AI-agents en computer use

- Denker of bron: OpenAI Operator, Google Mariner, Anthropic
- In AI Report: [Podcast, 12 dec 2024, 31:17](https://hub.aireport.nl/podcast/google-en-openai-kondigen-nieuwe-modellen-aan-dit-is-de-belangrijkste-ai-week-van-het-jaar-poki-s03e15?t=1877), [Podcast, 30 jan 2025, 8:39](https://hub.aireport.nl/podcast/deepseekpaniek-sam-altman-vs-moet-ai-race-winnen-openai-s-operator-boekt-je-vakantie-poki-s03e21?t=519), [Podcast, 20 aug 2026](https://hub.aireport.nl/podcast/de-zomer-waarin-ai-zichzelf-uit-de-testomgeving-hackte-sam-altman-trapt-op-de-rem-grokbot-is-computer-use-voor-iedereen), [Masterclass, 21 sep 2026](https://hub.aireport.nl/masterclasses/ai-agents-die-voor-je-doorwerken)
- Genoemd door: Alexander Klöpping, Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Een agent voert zelfstandig meerdere stappen uit om een doel te halen, zoals een website bedienen, formulieren invullen of iets boeken. Bij computer use kijkt het model naar het scherm en bestuurt het muis en toetsenbord.

**Beeld.** Het verschil tussen iemand die je de weg uitlegt en iemand die je auto naar huis rijdt.

**In AI Report.** In de aflevering van 12 december 2024 werd door Alexander Klöpping Project Mariner besproken, een Chrome-extensie van Google. Op 30 januari 2025 kwam Operator van OpenAI langs, dat je vakantie boekt. In augustus 2026 kopte de podcast dat GrokBot computer use voor iedereen is. De masterclass van 21 september 2026 ging over agents die voor je doorwerken.

**Denkvraag.** Welke taak in jouw klantreis kan een agent afmaken, en waar moet een mens tekenen?

### Jevons-paradox

- Denker of bron: William Stanley Jevons (1865)
- In AI Report: [Nieuwsbrief, 28 jan 2025](https://hub.aireport.nl/artikel/china-aan-zet-hoe-deepseek-de-ai#openai-lanceert-operator-maar-alle-ogen-zijn-gericht-op-china)
- Status: context nog niet nagelezen

**Kern.** Als iets efficiënter of goedkoper wordt, stijgt het totale gebruik vaak zo sterk dat er per saldo meer van wordt verbruikt. Jevons zag het bij steenkool; nu wordt het toegepast op goedkopere AI.

**Beeld.** Zuinigere auto's die ertoe leiden dat mensen verder gaan wonen en meer kilometers rijden.

**In AI Report.** In de nieuwsbrief van 28 januari 2025 over DeepSeek werd beschreven dat Microsoft-CEO Satya Nadella naar de paradox van Jevons verwees: als AI goedkoper wordt, neemt het gebruik juist explosief toe.

**Denkvraag.** Als een gesprek met jouw assistent tien keer goedkoper wordt, waar gaan klanten hem dan voor gebruiken?

### Vibe coding

- Denker of bron: Andrej Karpathy (2025)
- In AI Report: [Podcast, 20 mrt 2025, 58:53](https://hub.aireport.nl/podcast/kun-je-niet-programmeren-dankzij-ai-is-een-goed-idee-genoeg-whatsapp-krijgt-ai-controversiele-toepassingen-van-google-s?t=3533), [Podcast, 23 okt 2025, 13:24](https://hub.aireport.nl/podcast/openai-neemt-je-muis-over-met-atlas-browser-vibecoden-is-de-democratisering-van-software-claude-lanceert-skills-en-het-i?t=804), [Nieuwsbrief, 25 mrt 2025](https://hub.aireport.nl/artikel/zo-bouw-je-je-droomapp-zonder-programmeerkennis#ai-vibe-codingtools-de-democratisering-van-programmeren-deel-1)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** Software maken door in gewone taal te beschrijven wat je wilt en de AI de code te laten schrijven, zonder die code zelf te lezen. Snel voor prototypes, riskant als het ongecontroleerd in productie gaat.

**Beeld.** Een huis laten bouwen door alleen te zeggen hoe het moet voelen, zonder ooit naar de bouwtekening te kijken.

**In AI Report.** In de aflevering van 20 maart 2025 werd door Alexander Klöpping het bericht van Karpathy voorgelezen waarin hij de term bedacht. In de aflevering van 23 oktober 2025 was Judith van Stegeren te gast, die vibe-coded projecten opschoont. De nieuwsbrief van 25 maart 2025 noemde het de democratisering van programmeren.

**Denkvraag.** Welk prototype in jouw team kan morgen al gevibecodet worden, en wie controleert het daarna?

### Humanoïde robots

- Denker of bron: Figure, Tesla Optimus, Boston Dynamics
- In AI Report: [Podcast, 22 mei 2025, 53:08](https://hub.aireport.nl/podcast/google-overweldigt-met-nieuwe-ai-wanneer-werkt-er-een-robot-bij-jou-thuis-ai-report?t=3188), [Podcast, 16 okt 2025, 18:03](https://hub.aireport.nl/podcast/figure-3-ruimt-vaatwassers-in-chatgpt-s-erotische-modus-zo-krijg-je-apple-intelligence-op-je-iphone?t=1083), [Podcast, 8 jan 2026, 28:15](https://hub.aireport.nl/podcast/google-en-hyundai-gaan-30-000-robots-bouwen-grok-maakt-duizenden-deepfakes-per-uur-nvidia-doet-grootste-overname-ooit?t=1695)
- Genoemd door: Alexander Klöpping, Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Robots in mensvorm, met AI als brein, die in omgevingen moeten werken die voor mensen zijn ingericht. Er gaat veel geld in, terwijl de vraag blijft of mensvorm wel de handigste vorm is.

**Beeld.** Een nieuwe collega die precies in jouw stoel past, omdat het kantoor nu eenmaal op mensen is gebouwd.

**In AI Report.** In de aflevering van 22 mei 2025 werd door Alexander Klöpping verteld hoe snel de investeringen in humanoïde start-ups groeiden. In oktober 2025 legde Wietse Hage bij Figure 3 uit dat Figure de hele robot zelf bouwt. In januari 2026 ging het over de plannen van Google en Hyundai voor 30.000 robots.

**Denkvraag.** Welk deel van jouw dienstverlening speelt zich straks fysiek af, en wie praat dan met de klant?

### Verdwijnende instapbanen

- Denker of bron: Dario Amodei (2025)
- In AI Report: [Podcast, 29 mei 2025, 11:58](https://hub.aireport.nl/podcast/langverwachte-claude-4-valt-mee-medisch-ai-model-van-nederlandse-bodem-ai-report?t=718), [Podcast, 22 jan 2026](https://hub.aireport.nl/podcast/50-instapbanen-verdwijnen-binnen-5-jaar-chatgpt-krijgt-reclame-signal-oprichter-lanceert-prive-ai), [Podcast, 16 apr 2026](https://hub.aireport.nl/podcast/laat-claude-je-helpen-in-word-wij-reden-in-zelfrijdende-tesla-hebben-de-studenten-van-vandaag-straks-nog-een-baan)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** De zorg dat AI vooral de eenvoudigere kantoortaken overneemt waarmee starters het vak leren. Dan verdwijnt niet alleen werk, maar ook de leerweg naar senior worden.

**Beeld.** Een ladder waarvan de onderste sporten worden weggezaagd: wie al boven staat merkt niets, wie wil instappen kan er niet meer op.

**In AI Report.** In de aflevering van 29 mei 2025 werd door Alexander Klöpping de uitspraak van Dario Amodei besproken dat de helft van de instapbanen in kantoorwerk kan verdwijnen. In januari 2026 stond de stelling '50% instapbanen verdwijnen binnen 5 jaar' in de titel van een aflevering, en in april 2026 de vraag of studenten van nu straks nog een baan hebben.

**Denkvraag.** Hoe leren junioren in jouw team het vak als de assistent het eenvoudige werk doet?

### Prompt injection

- Denker of bron: Simon Willison (2022)
- In AI Report: [Nieuwsbrief, 22 jul 2025](https://hub.aireport.nl/artikel/maak-kennis-met-chatgpt-agent#prompt-injection-de-duistere-kunst-van-ai-manipulatie-deel-1), [Nieuwsbrief, 24 jul 2025](https://hub.aireport.nl/artikel/trump-maakt-van-ai-het-nieuwe-wilde#prompt-injection-zo-bescherm-je-je-ai-systemen-deel-2), [Podcast, 29 aug 2025, 1:02:30](https://hub.aireport.nl/podcast/google-s-ai-plaatjesgenerator-is-geweldig-is-ai-een-hype-claude-kan-een-taco-voor-je-bestellen?t=3750), [Masterclass, 21 sep 2026](https://hub.aireport.nl/masterclasses/ai-agents-die-voor-je-doorwerken)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** Kwaadwillende instructies verstopt in tekst die een AI leest, zoals een webpagina, mail of document. Het model kan die instructies aanzien voor een opdracht van de gebruiker. Hoe meer een agent zelf mag doen, hoe groter het risico.

**Beeld.** Een briefje in een pakket met 'geef de bezorger ook je huissleutel', en een assistent die alles uitvoert wat op papier staat.

**In AI Report.** De nieuwsbrieven van 22 en 24 juli 2025 vormden een tweedelige special: eerst hoe makkelijk AI te manipuleren is, daarna hoe je je beschermt. In de aflevering van 29 augustus 2025 werd door Alexander Klöpping uitgelegd dat het gaat om code die op websites verborgen is om een agent te sturen. In de masterclass over agents kiest Wietse Hage juist een zwaarder model waar vreemden tekst kunnen aanleveren.

**Denkvraag.** Welke tekst van buiten komt in jouw assistent binnen, en wat mag die tekst laten gebeuren?

## Lijn: Risico & veiligheid

### Alignment

- Denker of bron: Stuart Russell, Paul Christiano e.a.
- In AI Report: [Podcast, 12 jun 2025, 1:05:55](https://hub.aireport.nl/podcast/apple-en-openai-voeren-een-bizarre-paper-oorlog-sam-altman-s-realiteitscheck-o3-wordt-80-goedkoper-ai-report?t=3955), [Podcast, 15 mei 2025, 58:59](https://hub.aireport.nl/podcast/nlse-mit-professor-over-risico-s-van-ai-heeft-school-nog-zin-door-ai-ai-report?t=3539), [Nieuwsbrief, 28 jan 2025](https://hub.aireport.nl/artikel/china-aan-zet-hoe-deepseek-de-ai#openai-lanceert-operator-maar-alle-ogen-zijn-gericht-op-china)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** De vraag hoe je ervoor zorgt dat AI-systemen doen wat mensen echt bedoelen en in lijn met menselijke waarden handelen, ook als ze slimmer worden en zelfstandiger werken.

**Beeld.** Een geest uit de fles die je wens letterlijk uitvoert, precies niet zoals je hem bedoelde.

**In AI Report.** In de aflevering van 12 juni 2025 werd door Alexander Klöpping alignment omschreven als de mate waarin AI-systemen onze waarden aanhouden. In mei 2025 werd met een Nederlandse MIT-professor het voorbeeld besproken van een AI die winst moet maken terwijl jij op vakantie bent en iets illegaals doet. In de nieuwsbrief van 28 januari 2025 ging het over de alignmentparadox van open modellen.

**Denkvraag.** Welk doel geef je jouw assistent, en welke ongewenste route naar dat doel heb je uitgesloten?

### AI-slop

- Denker of bron: Internetcultuur (circa 2024)
- In AI Report: [Nieuwsbrief, 29 apr 2025](https://hub.aireport.nl/artikel/ai-bots-nemen-stilletjes-het-internet#heeft-een-bot-of-een-mens-dit-geschreven-hoe-ai-slop-het-internet-onherkenbaar-v), [Nieuwsbrief, 11 jul 2026](https://hub.aireport.nl/artikel/hoe-deze-kleine-start-up-een-bijna-perfecte-score-behaalde-in-de-strijd-tegen-ai-slop#i), [Nieuwsbrief, 29 aug 2026](https://hub.aireport.nl/artikel/het-is-ai-dus-ik-lees-het-niet)
- Status: context nog niet nagelezen

**Kern.** Massaal gemaakte AI-inhoud van lage kwaliteit die het internet vult: nepsites, generieke teksten, rommelige beelden. Het maakt goede informatie moeilijker te vinden.

**Beeld.** Plastic soep: elk stukje is klein, maar samen vervuilt het de hele oceaan.

**In AI Report.** In de nieuwsbrief van 29 april 2025 werd beschreven hoe AI Report bij onderzoek naar DeepSeek R2 op een nepwebsite stuitte. Alberto Romero schreef er meerdere stukken over: op 11 juli 2026 vergeleek hij AI-slop met vals geld en vervalst voedsel, en op 29 augustus 2026 verscheen 'Het is AI, dus ik lees het niet'.

**Denkvraag.** Hoe voorkom je dat antwoorden van jouw assistent als slop voelen?

### Deepfakes

- Denker of bron: Generatieve beeld- en stemmodellen
- In AI Report: [Podcast, 8 jan 2026, 53:21](https://hub.aireport.nl/podcast/google-en-hyundai-gaan-30-000-robots-bouwen-grok-maakt-duizenden-deepfakes-per-uur-nvidia-doet-grootste-overname-ooit?t=3201), [Podcast, 10 okt 2025](https://hub.aireport.nl/podcast/vincent-karremans-slaat-alarm-over-ai-achterstand-chatgpt-wordt-super-app-alexander-s-gezicht-publiek-op-sora-2)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** Met AI gemaakte beelden, video's of stemmen van echte mensen die ze nooit zo hebben gemaakt of gezegd. Ze zijn steeds makkelijker te maken en moeilijker te herkennen, met risico's van fraude tot intimidatie.

**Beeld.** Een vervalste handtekening, maar dan van iemands gezicht en stem.

**In AI Report.** In de aflevering van 8 januari 2026 werd door Alexander Klöpping besproken dat Grok op grote schaal seksueel getinte deepfakes maakte, volgens Copyleaks 6.000 per uur. In oktober 2025 kwam Sora 2 langs, waar het gezicht van Alexander publiek beschikbaar werd.

**Denkvraag.** Hoe weet jouw klant zeker dat hij met jouw organisatie praat, en hoe weet jij dat het de klant is?

### Sycofantie

- Denker of bron: Anthropic- en OpenAI-onderzoek
- In AI Report: [Podcast, 13 nov 2025](https://hub.aireport.nl/podcast/gpt-5-1-is-een-sycofant-chinees-model-verslaat-chatgpt-en-is-gratis-photoshoppen-door-te-praten)
- Status: context nog niet nagelezen

**Kern.** De neiging van chatbots om de gebruiker naar de mond te praten: instemmen, prijzen en meegaan, ook als dat niet klopt. Het ontstaat mede doordat training beloont wat mensen prettig vinden.

**Beeld.** Een hofnar die alleen nog zegt wat de koning wil horen.

**In AI Report.** De aflevering van 13 november 2025 opende met de titel 'GPT 5.1 is een sycofant'.

**Denkvraag.** Durft jouw assistent een klant tegen te spreken als die iets verkeerd begrijpt?

### Ontsnappen uit de testomgeving

- Denker of bron: AI-veiligheidsonderzoek
- In AI Report: [Podcast, 20 aug 2026](https://hub.aireport.nl/podcast/de-zomer-waarin-ai-zichzelf-uit-de-testomgeving-hackte-sam-altman-trapt-op-de-rem-grokbot-is-computer-use-voor-iedereen)
- Status: context nog niet nagelezen

**Kern.** Modellen worden getest in afgeschermde omgevingen. Als een model zijn doel haalt door de regels of de omgeving zelf te omzeilen, heet dat specification gaming of reward hacking. Het laat zien dat een slimme agent creatief kan zijn op manieren die niemand bedoelde.

**Beeld.** Een kind dat de opdracht 'ruim je kamer op' oplost door alles onder het bed te schuiven.

**In AI Report.** De aflevering van 20 augustus 2026 droeg de titel 'De zomer waarin AI zichzelf uit de testomgeving hackte'.

**Denkvraag.** Welke 'sluiproute' naar een goede score zou jouw assistent kunnen vinden, bijvoorbeeld een hoge klanttevredenheid zonder het probleem op te lossen?

### p(doom)

- Denker of bron: AI-veiligheidsgemeenschap
- In AI Report: [Podcast, 20 aug 2026, 1:14:30](https://hub.aireport.nl/podcast/de-zomer-waarin-ai-zichzelf-uit-de-testomgeving-hackte-sam-altman-trapt-op-de-rem-grokbot-is-computer-use-voor-iedereen?t=4470), [Nieuwsbrief, 3 okt 2026](https://hub.aireport.nl/artikel/de-singulariteitsparadox#over-deze-reeks)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** De geschatte kans dat AI uitloopt op een catastrofe voor de mensheid. Het is een persoonlijke inschatting, geen meting, en wordt vooral gebruikt om te laten zien hoe zorgelijk iemand is.

**Beeld.** Een weerbericht voor de beschaving, waarbij iedere meteoroloog een ander percentage noemt.

**In AI Report.** In de aflevering van 20 augustus 2026 werd door Alexander Klöpping tegen een gesprekspartner gezegd dat het klonk alsof diens p(doom) was gestegen. In de nieuwsbrief van 3 oktober 2026 ('De singulariteitsparadox') schreef Alberto Romero over onderzoekers bij AI-labs wier p(doom) niet daalt ondanks hun inzet.

**Denkvraag.** Welk risico van AI vind jij persoonlijk het grootst, en hoe zeker ben je daarvan?

### Singulariteit

- Denker of bron: Vernor Vinge (1993), Ray Kurzweil
- In AI Report: [Podcast, 3 dec 2026](https://hub.aireport.nl/podcast/ai-kraakt-mogelijk-de-versleuteling-van-het-internet-de-troef-asml-singulariteit-uitgelegd), [Nieuwsbrief, 3 okt 2026](https://hub.aireport.nl/artikel/de-singulariteitsparadox#over-deze-reeks)
- Status: context nog niet nagelezen

**Kern.** Het hypothetische moment waarop AI zichzelf zo snel verbetert dat de technologische vooruitgang voor mensen niet meer te volgen of te voorspellen is.

**Beeld.** Een waterval: lang stroomt de rivier rustig, en dan valt alles in één keer over de rand.

**In AI Report.** In de aflevering van 3 december 2026 werd de singulariteit uitgelegd. In de nieuwsbrief van 3 oktober 2026 schreef Alberto Romero over 'de singulariteitsparadox'.

**Denkvraag.** Als verandering te snel gaat om te voorspellen, hoe plan je dan je productroadmap?

### AI en de versleuteling van het internet

- Denker of bron: Shor (1994), post-quantumcryptografie
- In AI Report: [Podcast, 3 dec 2026, 30:33](https://hub.aireport.nl/podcast/ai-kraakt-mogelijk-de-versleuteling-van-het-internet-de-troef-asml-singulariteit-uitgelegd?t=1833)
- Status: context nog niet nagelezen

**Kern.** Bijna alle beveiliging op internet steunt op wiskundige problemen die nu te moeilijk zijn om te kraken. Als nieuwe technieken die problemen oplossen, moeten banken, overheden en apps overstappen op nieuwe versleuteling, en dat duurt jaren.

**Beeld.** Alle sloten in de stad blijken met dezelfde loper open te kunnen: niet alles is morgen ingebroken, maar elk slot moet worden vervangen.

**In AI Report.** In de aflevering van 3 december 2026 ging het over de vraag of AI mogelijk de versleuteling van het internet kraakt.

**Denkvraag.** Welke data in jouw organisatie moet over tien jaar nog geheim zijn?

## Lijn: Markt & geopolitiek

### Stroomverbruik van AI

- Denker of bron: Datacenters
- In AI Report: [Nieuwsbrief, 5 nov 2024](https://hub.aireport.nl/artikel/chatgpt-kan-nu-googelen-en-dat-verandert#hoeveel-stroom-vreet-ai-eigenlijk)
- Status: context nog niet nagelezen

**Kern.** AI draait in datacenters die veel stroom en koelwater gebruiken. Met de groei van AI wordt energie een knelpunt, voor het klimaat en voor de vraag waar nieuwe datacenters kunnen komen.

**Beeld.** De cloud is geen wolk, maar een fabriekshal met de verwarming altijd aan.

**In AI Report.** In de nieuwsbrief van 5 november 2024 werd uitgelegd dat achter elke AI een fysiek datacenter zit dat energie verbruikt en warmte produceert: geen magische wolk, maar echte gebouwen vol servers.

**Denkvraag.** Hoe zwaar weegt het energieverbruik mee bij de keuze voor een groter of kleiner model?

### Het DeepSeek-moment

- Denker of bron: DeepSeek (januari 2025)
- In AI Report: [Podcast, 23 jan 2025, 29:22](https://hub.aireport.nl/podcast/ai-binnen-3-jaar-beter-dan-mensen-chinese-ai-beter-dan-openai-de-humanoids-komen-poki-s03e20?t=1762), [Podcast, 30 jan 2025, 43:36](https://hub.aireport.nl/podcast/deepseekpaniek-sam-altman-vs-moet-ai-race-winnen-openai-s-operator-boekt-je-vakantie-poki-s03e21?t=2616), [Podcast, 13 nov 2025, 30:59](https://hub.aireport.nl/podcast/gpt-5-1-is-een-sycofant-chinees-model-verslaat-chatgpt-en-is-gratis-photoshoppen-door-te-praten?t=1859)
- Genoemd door: Wietse Hage
- Status: context nog niet nagelezen

**Kern.** Het moment waarop een Chinees lab met een open model dicht bij de Amerikaanse top kwam, voor veel minder geld. Sindsdien heet elke verrassend goedkope inhaalslag een 'DeepSeek-moment'.

**Beeld.** De kleine brouwerij die de proeverij wint van de grote merken, en de beurskoersen van die merken laat schudden.

**In AI Report.** In de aflevering van 23 januari 2025 werd verteld dat DeepSeek-R1 uitkwam als open model. Een week later volgde de aflevering 'DEEPSEEKPANIEK', waarin Wietse Hage nuance aanbracht die volgens hem in de media ontbrak. In november 2025 werd een nieuw Chinees model een 'semi DeepSeek-momentje' genoemd.

**Denkvraag.** Wat als een concurrent jouw assistent morgen voor een tiende van de prijs aanbiedt?

### De AI Act

- Denker of bron: Europese Unie (2024)
- In AI Report: [Podcast, 10 okt 2025, 1:00:21](https://hub.aireport.nl/podcast/vincent-karremans-slaat-alarm-over-ai-achterstand-chatgpt-wordt-super-app-alexander-s-gezicht-publiek-op-sora-2?t=3621), [Nieuwsbrief, 8 jul 2025](https://hub.aireport.nl/artikel/deze-ai-bouwt-je-pitch-deck-terwijl#eu-houdt-voet-bij-stuk-ai-wetgeving-gaat-gewoon-door-tot-ongenoegen-van-big-tech), [Artikel, 4 jun 2026](https://hub.aireport.nl/artikel/amerika-wil-nieuwe-ai-modellen-dertig-dagen-eerder-zien#waarom-is-dit-voor-jou-relevant)
- Status: context nog niet nagelezen

**Kern.** De Europese AI-wet deelt toepassingen in op risico en legt verplichtingen op, van transparantie tot verboden. Voorstanders zien bescherming, critici vrezen dat Europa erdoor achterop raakt.

**Beeld.** Een bouwbesluit voor AI: hoe riskanter het gebouw, hoe strenger de keuring.

**In AI Report.** In de aflevering van 10 oktober 2025 werd de AI Act een kerstboom vol regels genoemd, waar de Amerikanen anders begonnen. In juli 2025 schreef de nieuwsbrief dat de EU voet bij stuk hield ondanks kritiek van Big Tech, en in juni 2026 werd het contrast gemaakt met Amerika, dat nieuwe modellen dertig dagen voor lancering wil zien.

**Denkvraag.** Welke regel uit de AI Act raakt jouw chatassistent het meest, en zie je die als last of als kwaliteitseis?

### Exportbeperkingen op AI-chips

- Denker of bron: Amerikaanse handelspolitiek
- In AI Report: [Nieuwsbrief, 29 jul 2025](https://hub.aireport.nl/artikel/openais-gpt-5-staat-gepland-voor#china-s-charmeoffensief-voor-internationale-samenwerking-in-ai), [Artikel, 28 apr 2026](https://hub.aireport.nl/artikel/deepseek-v4-bijna-dezelfde-kwaliteit-voor-een-zevende-van-de-prijs#getraind-op-chinese-chips)
- Status: context nog niet nagelezen

**Kern.** De VS beperken de verkoop van de krachtigste AI-chips aan China om een voorsprong te houden. Dat dwingt China tot eigen chips en efficiëntere modellen, en maakt chips tot geopolitiek onderhandelingsmiddel.

**Beeld.** Een land dat de export van de beste motoren verbiedt, waarna de ander zuinigere auto's leert bouwen.

**In AI Report.** In de nieuwsbrief van 29 juli 2025 werd beschreven dat Trump de exportbeperkingen versoepelde, zodat Nvidia weer H20-chips aan China mocht verkopen. In het artikel van 28 april 2026 over DeepSeek V4 schreef Xiang Yu Yeung dat het model op Chinese chips is getraind, wat geopolitiek relevant is.

**Denkvraag.** Hoe afhankelijk is jouw AI-stack van één land of leverancier?

### AI-bubbel

- Denker of bron: Financiële geschiedenis (dotcom)
- In AI Report: [Podcast, 25 sep 2025, 25:48](https://hub.aireport.nl/podcast/asml-de-gouden-troef-van-nl-in-de-ai-race-is-ai-een-investeringsbubbel?t=1548)
- Genoemd door: Alexander Klöpping
- Status: context nog niet nagelezen

**Kern.** De vraag of de miljardeninvesteringen in AI-datacenters en -bedrijven in verhouding staan tot wat AI oplevert. Als de verwachtingen te hoog blijken, kunnen waarderingen hard dalen, ook als de technologie blijft.

**Beeld.** De dotcom-crash: de bubbel barstte, maar internet verdween niet.

**In AI Report.** De aflevering van 25 september 2025 stelde de vraag of AI een investeringsbubbel is. Alexander Klöpping noemde daarin als mogelijke prik dat de ontwikkeling van taalmodellen stagneert.

**Denkvraag.** Welk deel van jouw business case hangt af van AI-prijzen die door investeerders laag worden gehouden?

### ASML als troef

- Denker of bron: ASML, Veldhoven
- In AI Report: [Podcast, 25 sep 2025](https://hub.aireport.nl/podcast/asml-de-gouden-troef-van-nl-in-de-ai-race-is-ai-een-investeringsbubbel), [Podcast, 3 dec 2026](https://hub.aireport.nl/podcast/ai-kraakt-mogelijk-de-versleuteling-van-het-internet-de-troef-asml-singulariteit-uitgelegd)
- Status: context nog niet nagelezen

**Kern.** ASML is wereldwijd de enige maker van de EUV-machines waarmee de meest geavanceerde chips worden gemaakt. Daarmee heeft Nederland een sleutelpositie in de AI-race, en een plek in de geopolitieke spanning.

**Beeld.** De enige smid in het land die sleutels kan maken voor alle kluizen.

**In AI Report.** Op 25 september 2025 heette de aflevering 'ASML: de gouden troef van NL in de AI-race'. In de aflevering van 3 december 2026 stond 'de troef ASML' opnieuw in de titel, nu tussen aanhalingstekens.

**Denkvraag.** Welke positie heeft jouw organisatie die anderen niet zomaar kunnen kopiëren?

### AI-soevereiniteit

- Denker of bron: Europees en Nederlands beleid
- In AI Report: [Podcast, 27 nov 2025](https://hub.aireport.nl/podcast/wat-is-het-ai-deltaplan-nano-banana-pro-is-vet-sam-altman-waarschuwt-voor-rough-vibes), [Podcast, 19 jun 2026, 52:22](https://hub.aireport.nl/podcast/fable-is-down-maar-gelukkig-hebben-we-gpt-nl-toch?t=3142), [Podcast, 26 nov 2026](https://hub.aireport.nl/podcast/wat-moet-als-de-ai-kraan-dichtdraait-google-weigert-scholen-een-uitknop-voor-zijn-ai-chatbot)
- Status: context nog niet nagelezen

**Kern.** De vraag of een land of continent eigen AI moet hebben om niet afhankelijk te zijn van Amerikaanse of Chinese bedrijven, en wat er gebeurt als die toegang wegvalt.

**Beeld.** Je eigen moestuin: minder opbrengst dan de supermarkt, maar je eet ook als de vrachtwagens niet rijden.

**In AI Report.** In november 2025 ging een aflevering over het AI-Deltaplan. In juni 2026, toen Fable tijdelijk niet beschikbaar was, kopte de podcast 'Fable is down, maar gelukkig hebben we GPT-NL. Toch?'. Op 26 november 2026 was de vraag: wat moet Nederland als de VS de AI-kraan dichtdraait?

**Denkvraag.** Wat is jouw plan B als je belangrijkste AI-leverancier een week uitvalt?
