[English](TIMELINE.md) | [Español](TIMELINE.es.md) | [Português](TIMELINE.pt.md) | [日本語](TIMELINE.ja.md) | [한국어](TIMELINE.ko.md) | **Deutsch** | [Français](TIMELINE.fr.md) | [Türkçe](TIMELINE.tr.md) | [繁體中文](TIMELINE.zh-TW.md) | [简体中文](TIMELINE.zh-CN.md) | [Русский](TIMELINE.ru.md) | [العربية](TIMELINE.ar.md)

---

# Google Gemma 4: Umfassende Analyse vom Leak bis zum Hype

**Google Gemma 4 wurde am 2. April 2026 offiziell vorgestellt und markiert den bislang groessten Generationssprung in der Gemma-Reihe.** Erstmals kommt die **Apache-2.0-Lizenz** zum Einsatz (alle bisherigen Gemma-Versionen standen unter restriktiven Lizenzen). Es stehen 4 Modellgroessen zur Verfuegung (E2B, E4B, 26B MoE, 31B Dense), die nativ Text, Bild, Video und Audio als vier Modalitaeten unterstuetzen, bei einem maximalen Kontextfenster von **256K Tokens**. Im AIME 2026 Mathematik-Benchmark stieg das 31B-Modell von 20,8 % bei Gemma 3 auf **89,2 %**, die Programmierfaehigkeit (LiveCodeBench) sprang von 29,1 % auf 80,0 % -- damit hat Gemma den Sprung von "brauchbar" zu "konkurrenzfaehig mit den besten grossen Modellen" vollzogen. Innerhalb von 48 Stunden nach der Veroeffentlichung ueberschritten die Ollama-Downloads 207.000, und bis zum 10. April lag die kumulative Downloadzahl bei ueber **400 Millionen**.

---

## Die vollstaendige Entwicklungsgeschichte der Gemma-Reihe

Um die Bedeutung von Gemma 4 zu verstehen, muss man die gesamte Entwicklung der Serie nachverfolgen. Seit Anfang 2024 iteriert Google die Gemma-Reihe in einem Rhythmus von etwa sechs Monaten bis einem Jahr, wobei jede Generation bei Architektur, Modalitaeten und Offenheit deutliche Fortschritte brachte.

**Gemma 1 (21. Februar 2024)** war Googles erste Open-Weights-Modellreihe fuer Entwickler mit zwei Parametergroessen (2B und 7B), basierend auf derselben technischen Grundlage wie Gemini. Zwei Monate spaeter, am 9. April, erschien **CodeGemma** (2B/7B) mit Fokus auf Codegenerierung.

**Gemma 2 (27. Juni 2024)** wurde auf der Google I/O 2024 (14. Mai) angekuendigt und anschliessend offiziell veroeffentlicht. Die Parametergroessen wuchsen auf 9B und 27B, es wurden Grouped Query Attention (GQA) und ein Kontextfenster von 80.000 Tokens eingefuehrt. Am 31. Juli folgten eine 2B-Variante sowie das Sicherheitsbewertungsmodell ShieldGemma. Spaeter im selben Jahr erschienen das Vision-Language-Modell PaliGemma und dessen Upgrade PaliGemma 2.

**Gemma 3 (12. Maerz 2025)** brachte mehrere entscheidende Durchbrueche: **erstmals multimodale Faehigkeiten** (Text- und Bildeingabe), eine Erweiterung des Kontextfensters von 8K auf **128K Tokens**, Unterstuetzung fuer **ueber 140 Sprachen** sowie vier Groessen (1B, 4B, 12B, 27B). In der LMArena erreichte es 1338 Elo und uebertraf damit viele deutlich groessere Modelle. Auf der Google I/O 2025 am 22. Mai stellte Google **Gemma 3n** (E2B/E4B) vor, optimiert fuer Edge-Geraete, und fuehrte die **Per-Layer Embeddings (PLE)**-Innovation ein, die spaeter in Gemma 4 eine wichtige Rolle spielen sollte.

| Generation | Veroeffentlichung | Abstand zur Vorgaenger | Wesentliche Neuerungen |
|------|---------|------------|---------|
| Gemma 1 | 21.02.2024 | -- | Erstes Open-Weights-Modell |
| Gemma 2 | 27.06.2024 | ~4 Monate | 27B Parameter, GQA |
| Gemma 3 | 12.03.2025 | ~8,5 Monate | Multimodal, 128K Kontext |
| Gemma 3n | 22.05.2025 | ~2 Monate (Unterversion) | Edge-Optimierung, PLE |
| Gemma 4 | 02.04.2026 | ~12,5 Monate | Apache 2.0, MoE, 256K, Audio |

---

## Das "significant-otter"-Leak und die Vorzeichen vor der Veroeffentlichung

Etwa eine Woche vor der offiziellen Veroeffentlichung von Gemma 4 sorgten eine Reihe von Leaks und Andeutungen fuer Aufregung in der Community.

**28.--29. Maerz 2026**: In der LMSYS Chatbot Arena tauchte ein anonymes Modell mit dem Codenamen **"significant-otter"** auf. Auf die Frage nach seiner Identitaet antwortete das Modell direkt: *"I am Gemma 4, a large language model developed by Google DeepMind."* Nutzer des Reddit-Subreddits r/LocalLLaMA entdeckten dieses Leak als Erste. Sie bemerkten die schnelle Antwortgeschwindigkeit des Modells, das Bestehen grundlegender Faehigkeitstests und dass es sich nicht um ein reines Reasoning-Modell handelte. Weitere Leak-Informationen deuteten auf 2B- und 4B-Dense-Varianten sowie ein **120B/15B-active MoE-Modell** hin (dieses grosse Modell wurde bis heute nicht offiziell veroeffentlicht). Das Ereignis wurde von barnacle.ai, KuCoin News, diversen AI-Newslettern und Reddit-Diskussionen breit aufgegriffen.

**Ende Maerz bis Anfang April**: Auf Hugging Face wurde die Sammlung "Gemma models family" von Google aktualisiert -- genau dasselbe Muster wie vor den Releases von Gemma 2 und Gemma 3. Community-Beobachter flaggten dies als Signal fuer eine bevorstehende Veroeffentlichung.

**2. April, fruehe Morgenstunden (wenige Stunden vor dem Release)**: Google-DeepMind-CEO **Demis Hassabis** postete auf X **vier Diamant-Emojis**, anschliessend veroeffentlichte **Logan Kilpatrick**, verantwortlich fuer Google AI Studio und die Gemini API, einen Beitrag mit nur einem einzigen Wort: **"Gemma."** Beide Posts wurden in der Community als Countdown-Signal gewertet und loesten eine Welle lebhafter Diskussionen vor der Veroeffentlichung aus.

---

## Architektur und technische Spezifikationen der vier Modelle

Gemma 4 ist eine Transformer-basierte Modellfamilie, die auf **Forschungsergebnissen von Gemini 3** aufbaut. Sie verwendet einen hybriden Attention-Mechanismus (abwechselnd lokale Sliding-Window-Attention und globale Full-Context-Attention) und fuehrt mehrere architektonische Innovationen ein.

**Spezifikationsuebersicht:**

| Modell | Architektur | Gesamtparameter | Effektive/aktive Parameter | Schichten | Kontextfenster | Modalitaeten |
|------|------|-------|-------------|------|-----------|------|
| E2B | Dense + PLE | 5,1B | 2,3B | 35 | 128K | Text, Bild, Video, **Audio** |
| E4B | Dense + PLE | 8B | 4,5B | 42 | 128K | Text, Bild, Video, **Audio** |
| 26B A4B | MoE | 25,2B | 3,8B | 30 | 256K | Text, Bild, Video |
| 31B | Dense | 30,7B | 30,7B | 60 | 256K | Text, Bild, Video |

Dabei ist 26B A4B das **erste MoE-Modell (Mixture of Experts) in der Gemma-Reihe**: Jede Schicht enthaelt 128 Experten, pro Token werden 8 Experten plus 1 geteilter Experte aktiviert, sodass zur Inferenzzeit nur etwa 3,8B Parameter aktiv sind -- die Geschwindigkeit liegt damit nahe an einem 4B-Dense-Modell.

**Zentrale Architekturinnovationen umfassen:** Per-Layer Embeddings (PLE) liefern fuer jede Decoder-Schicht ein eigenstaendiges Token-Level-Konditionierungssignal, anstatt alle Informationen in ein einzelnes Embedding zu packen; Shared KV Cache ermoeglicht es den letzten N Schichten, den Key-Value-Zustand vorheriger Schichten wiederzuverwenden, was Speicher spart; eine duale RoPE-Konfiguration nutzt Standard-RoPE in Sliding-Window-Schichten und skaliertes RoPE (p-RoPE) in globalen Schichten zur Unterstuetzung laengerer Kontexte; Unified Keys and Values optimieren den Speicherverbrauch bei langem Kontext. Der Vision Encoder unterstuetzt variable Seitenverhaeltnisse und ein konfigurierbares Token-Budget (70 bis 1.120 Tokens pro Bild). Der Audio Encoder (nur E2B/E4B) basiert auf einer USM-aehnlichen Conformer-Architektur und unterstuetzt Audioeingaben von bis zu 30 Sekunden. Der Wortschatz umfasst **262K Tokens** und unterstuetzt **ueber 140 Sprachen** (35+ sofort einsatzbereit). Als Aktivierungsfunktion dient GeGLU, als Normalisierung RMSNorm.

**Bei den Sonderfunktionen** unterstuetzt Gemma 4 konfigurierbare Denkmodi (ueber das `<|think|>`-Token koennen interne Reasoning-Ketten von 4.000+ Tokens erzeugt werden), nativen Function Calling und Tool-Nutzung, strukturierte JSON-Ausgabe, native System-Prompts (erstmals in der Gemma-Reihe wird die `system`-Rolle unterstuetzt), agentenbasierte Workflows mit Mehrschrittplanung, Objekterkennung und -lokalisierung (mit nativer JSON-Bounding-Box-Rueckgabe), Dokument-/PDF-Parsing, mehrsprachige OCR, Diagrammverstaendnis und Handschrifterkennung.

---

## Benchmark-Ergebnisse: Ein Generationssprung in der Leistung

Die Ergebnisse von Gemma 4 in den gaengigen Benchmarks sind eindrucksvoll -- insbesondere im Vergleich zu Gemma 3 27B zeigt sich bei nahezu jedem Messwert eine **Verdopplung oder noch staerkere Verbesserung**. Nachfolgend die offiziellen Zahlen aus den Model Cards (Instruction-Tuned-Versionen, Denkmodus aktiviert):

| Benchmark | 31B | 26B A4B | E4B | E2B | Gemma 3 27B |
|----------|-----|---------|-----|-----|-------------|
| MMLU Pro | **85,2 %** | 82,6 % | 69,4 % | 60,0 % | 67,6 % |
| AIME 2026 | **89,2 %** | 88,3 % | 42,5 % | 37,5 % | 20,8 % |
| GPQA Diamond | **84,3 %** | 82,3 % | 58,6 % | 43,4 % | 42,4 % |
| LiveCodeBench v6 | **80,0 %** | 77,1 % | 52,0 % | 44,0 % | 29,1 % |
| Codeforces ELO | **2150** | 1718 | 940 | 633 | 110 |
| MMMU Pro (Vision) | **76,9 %** | 73,8 % | 52,6 % | 44,2 % | 49,7 % |
| MATH-Vision | **85,6 %** | 82,4 % | 59,5 % | 52,4 % | 46,0 % |
| tau2-bench (Agent) | **76,9 %** | 68,2 % | 42,2 % | 24,5 % | 16,2 % |
| Arena AI Text Elo | **1452 (#3)** | 1441 (#6) | -- | -- | 1365 |

Einige Verbesserungen stechen besonders hervor: Die Mathematikfaehigkeit (AIME) stieg von 20,8 % auf 89,2 % -- ein **Plus von 68,4 Prozentpunkten**; die Programmierfaehigkeit (LiveCodeBench) legte um 50,9 Prozentpunkte zu; die Agent-Faehigkeit (tau2-bench) verbesserte sich um ueber 60 Prozentpunkte; der Codeforces-ELO-Wert stieg von 110 auf 2150, eine rund **20-fache Steigerung**. Das 31B-Modell belegt in der Arena AI Text-Rangliste **Platz 3 unter den offenen Modellen** (Platz 1 unter den US-amerikanischen offenen Modellen).

Bemerkenswert ist, dass die offiziellen Model Cards **MMLU Pro** (statt des klassischen MMLU) und **LiveCodeBench/Codeforces ELO** (statt HumanEval) als primaere Evaluierungsmetriken verwenden -- klassische MMLU- und HumanEval-Werte wurden in den offiziellen Materialien nicht berichtet. Ein Drittanbieter-Vergleichspapier (arXiv 2604.07035, 8. April 2026) analysierte den Genauigkeit-Effizienz-Tradeoff von Dense- und MoE-Reasoning-Sprachmodellen am Beispiel von Gemma 4, Phi-4 und Qwen3. Bislang hat **Google keinen formellen Technical Report zu Gemma 4 veroeffentlicht**.

---

## Plattformverfuegbarkeit: Beispiellose Oekosystemabdeckung am ersten Tag

Die Release-Strategie von Gemma 4 ist in der Geschichte offener Modelle nahezu einmalig -- **praktisch alle fuehrenden KI-Tools und Plattformen boten am 2. April Unterstuetzung an**. Dies deutet auf eine intensive Vorab-Koordination zwischen Google und seinen Oekosystem-Partnern hin.

**Am ersten Tag (2. April) verfuegbare Plattformen und Tools:**

- **Hugging Face**: Alle Varianten unter dem Namespace `google/gemma-4-*` hochgeladen; bis zum 10. April erreichte das 31B-Modell ueber 1,33 Mio. Downloads, das 26B ueber 1,05 Mio., und die Community hatte bereits ueber 1.156 Modelle mit dem Tag gemma4 erstellt
- **Google AI Studio / Gemini API**: 31B und 26B MoE sofort fuer Experimente und API-Aufrufe verfuegbar
- **Vertex AI**: Unterstuetzung fuer selbst gehostete Endpoints und Finetuning; Cloud Run ermoegliche Deployment auf NVIDIA RTX PRO 6000 GPUs
- **Kaggle**: Modellgewichte am selben Tag zum Download bereit, begleitet von der "Gemma 4 Good Challenge"
- **Ollama**: Unter dem Namen `gemma4` mit 17 Modell-Tags verfuegbar; bis zum 10. April ueber **1,8 Mio. Downloads**
- **LM Studio**: Eigene Modellseite unter lmstudio.ai/models/gemma-4, alle vier Varianten verfuegbar
- **NVIDIA NIM/NeMo**: Kostenloses Prototyping + NeMo Automodel Finetuning-Unterstuetzung + NVFP4-quantisierte Checkpoints
- **llama.cpp, vLLM, MLX, SGLang, Unsloth, Baseten, Keras, Docker**: Alle ab dem ersten Tag unterstuetzt

**Am 2.--3. April folgten Drittanbieter-API-Dienste:** OpenRouter (31B-Preise: $0,14/M Input, $0,40/M Output Tokens), Together AI, Fireworks AI, Replicate sowie ueber Hugging-Face-Inference-Provider angebundene Dienste wie Featherless AI, Scaleway, OVHcloud u. a.

**Stand 10. April noch ohne Gemma-4-Unterstuetzung:** **Groq** (Community-Feature-Request am 3. April eingereicht, aber noch nicht umgesetzt), **AWS Bedrock** (nur Gemma 3 gelistet; Gemma 4 muss ueber SageMaker selbst gehostet werden), **Azure AI Foundry** (ebenfalls nur Gemma 3; manuelles Deployment erforderlich).

---

## Community-Begeisterung und Diskussionen auf allen Plattformen

Die Social-Media-Resonanz auf Gemma 4 folgte einer klaren **dreiphasigen Kurve: "Leak-Aufwaermphase, Release-Explosion, Tiefenanalyse"**.

**Phase 1: Aufwaermphase (28. Maerz -- 1. April).** Das Auftauchen von "significant-otter" in der LMSYS Arena loeste zunaechst Diskussionen auf r/LocalLLaMA aus, die sich anschliessend auf X/Twitter und KI-Newsletter ausbreiteten. Demis Hassabis' Diamant-Emojis und Logan Kilpatricks Ein-Wort-Post heizten die Erwartungen weiter an.

**Phase 2: Explosionsphase (2.--4. April).** Am Erscheinungstag erhielt der Hacker-News-Beitrag *"Google releases Gemma 4 open models"* ueber **1.306 Upvotes** und landete mehrfach auf der Startseite. Der von AINews erfasste Aktivitaetsscore ueber 12 Subreddits und 544 Twitter-Accounts erreichte **3.412 Punkte**. Innerhalb von 48 Stunden ueberstiegen die Ollama-Downloads 207.000. Die viralste technische Demonstration stammte von llama.cpp-Gruender **Georgi Gerganov (@ggerganov)**: Gemma 4 26B A4B Q8_0 erreichte auf einem M2 Ultra eine Echtzeit-Videoverarbeitungsgeschwindigkeit von **300 t/s**.

**Phase 3: Phase der Tiefenanalyse (4.--10. April).** Die Community wechselte in den praktischen Einsatz- und Vergleichsmodus. Auf r/LocalLLaMA erschienen zahlreiche Praxisbeitraege, darunter Quantisierungsempfehlungen fuer "Gemma 4 for 16 GB VRAM", TurboQuant-KV-Cache-Quantisierungsexperimente sowie multimodale Finetuning-Tools fuer Apple Silicon (152 Upvotes auf HN). Eine Demo, die Gemma E2B auf einem M3 Pro fuer Echtzeit-Audio-Video-KI nutzte, erregte gleichzeitig auf Reddit und HN Aufsehen.

**In der chinesischsprachigen Community** sorgten mehrere virale Beitraege auf Zhihu fuer intensive Diskussionen ueber Gemma 4. Das Medium Xinzhiyuan titelte *"31B vernichtet 20-fach groessere Giganten"*. Ein als "hervorragender Antwortgeber im Bereich grosser Modelle" ausgezeichneter Tester kam zu folgendem Ergebnis: Die Qualitaet des 31B-Modells entspricht DeepSeek V3.2, wobei es nur **65 % der Tokens von Qwen3.5-27B** benoetigt, um dieselbe Ausgabequalitaet zu erreichen -- allerdings ist die **Reasoning-Stabilitaet deutlich geringer als bei Qwen3.5** (nur 1 von allen Testfragen lieferte bei 3 Durchlaeufen konsistente Ergebnisse, bei Qwen3.5 waren es 8). Zudem sorgte die Tatsache, dass **Gemma 4 nur 90 Minuten nach der Veroeffentlichung durch Heretic v1.2.0 gejailbreakt wurde** (KL-Divergenz lediglich 0,1522, nahezu kein Faehigkeitsverlust) auf Zhihu fuer breite Diskussionen ueber die grundsaetzlichen Grenzen von KI-Sicherheit.

---

## Lob und Kritik: Zwei Seiten der Community-Bewertung

**Fuenf Aspekte, die die Community besonders wuerdigt:** Die Apache-2.0-Lizenz wird weithin als "die wichtigste einzelne Aenderung" angesehen und beseitigt die rechtlichen Huerden fuer Unternehmen, die Gemma 1--3 geplagt hatten. Die **Parametereffizienz** beeindruckt -- 31B konkurriert mit Modellen ueber 200B, das 26B-MoE erreicht mit nur 3,8B aktiven Parametern nahezu die Qualitaet des 31B und wird als "bestes verfuegbares Intelligenz-Parameter-Verhaeltnis" bezeichnet. Die Edge-Deployment-Faehigkeit ermoeglicht den Betrieb von E2B mit nur 2 GB Arbeitsspeicher -- "zum ersten Mal koennen auch Nutzer mit wenig VRAM ein alltagstaugliches Modell lokal ausfuehren". Die Breite der Oekosystemabdeckung am ersten Tag ist beispiellos. Der Leistungssprung gegenueber Gemma 3 wird in der Community als "das ist keine inkrementelle Verbesserung, das ist ein voellig anderes Modell" bewertet.

**Die wesentlichen Kritikpunkte:** Die MoE-Inferenzgeschwindigkeit liegt unter den Erwartungen -- 26B A4B erreicht auf einer RTX 5060 Ti nur etwa 11 t/s, waehrend Qwen 3.5 35B-A3B 60+ t/s schafft; der MoE-Routing-Overhead ist erheblich. **Anfaengliche Probleme mit der Finetuning-Toolchain** -- PEFT konnte Gemma4ClippableLinear-Schichten nicht verarbeiten, reine Textdaten erforderten mm_token_type_ids usw. Die Community zeigte sich enttaeuscht, dass das geruechteweise groessere 120B-MoE-Modell nicht erschienen ist. Dass Audio nur bei den kleinen Modellen (E2B/E4B) und nicht bei 26B/31B unterstuetzt wird, gilt als Versaeumnis. Reasoning-Stabilitaet und Halluzinationsprobleme -- in einem botanischen Benchmark erhielt das Modell selbst mit Suchverstaerkung nur 2,5/5 Punkte. Redis-Gruender **antirez** loeste mit seiner Kritik auf HN eine breite Diskussion aus: *"Die Praesentation von ELO-Scores als primaere Benchmark-Metrik ist sehr irrefuehrend. Das grosse Dense-Gemma-4-Modell scheint bei den meisten Benchmarks nicht ueber Qwen 3.5 27B Dense hinauszugehen."*

**Konsens beim Vergleich mit den wichtigsten Wettbewerbern:** Der Vergleich mit **Qwen 3.5** war das meistdiskutierte Thema -- in den Benchmarks liegen beide nahe beieinander: Qwen 3.5 fuehrt leicht bei MMLU Pro (86,1 % vs. 85,2 %) und GPQA Diamond, Gemma 4 hat die Nase vorn bei AIME und Codeforces. Allerdings ist Qwen in der Inferenz schneller und bei Agent-Aufgaben zuverlaessiger. Ein HN-Kommentator fasste es so zusammen: "Gemma 4 fuehlt sich besser an, Qwen 3.5 laesst sich besser nutzen." Im Vergleich zu **Llama 4** hat Gemma 4 klare Vorteile bei der Lizenzoffenheit (Apache 2.0 vs. Llamas 700M-MAU-Beschraenkung) und der Deployment-Flexibilitaet (vom Smartphone bis zur Workstation vs. Llama nur auf Server-Ebene). Im Vergleich zu **DeepSeek V3.2** bewerteten Zhihu-Tester die Qualitaet von Gemma 4 31B als "vergleichbar", aber mit geringeren Parameterkosten. Bemerkenswert: **Das 31B-Modell reiht sich mit deutlich weniger Gesamtparametern als seine Konkurrenten neben Kimi K2.5 (744B-A40B) und GLM-5 (1T-A32B) unter die weltweit besten offenen Modelle ein**.

---

## Fazit: Gemma 4 definiert die Wettbewerbslandschaft offener Modelle neu

Gemma 4 ist nicht nur ein technisches Upgrade, sondern eine grundlegende Neuausrichtung von Googles Open-Source-KI-Strategie. Von restriktiven Lizenzen zu Apache 2.0, von reinem Text zu vier Modalitaeten, von einer reinen Dense-Architektur zu einem parallelen Dense+MoE-Ansatz -- die Summe dieser Veraenderungen macht Gemma 4 zum meistbeachteten Open-Model-Release des Jahres 2026. **Die eigentliche Innovation liegt nicht in einer einzelnen Architekturtechnik, sondern in der raffinierten Kombination bekannter Technologien wie PLE, Shared KV Cache, p-RoPE und 128-Experten-MoE** -- wie ein technischer Analyst auf Zhihu treffend formulierte: "Jeder einzelne Trick ist fuer sich genommen nicht neu, aber in der Kombination ist das Ergebnis ueberzeugend." Sebastian Raschkas Analyse bestaetigt dies: Die Architektur des 31B hat sich gegenueber Gemma 3 kaum veraendert; der Leistungssprung beruht hauptsaechlich auf Verbesserungen beim Trainingsrezept und den Daten.

Mit Blick auf die Zukunft wartet die Community noch auf drei Dinge: ob das geruechteweise 120B+-MoE-Modell noch erscheint, wann die Stabilitaet der Finetuning-Toolchain verbessert wird, und wann die native Integration in grosse Cloud-Plattformen wie AWS Bedrock und Azure folgt. Nathan Lamberts Einschaetzung trifft es vielleicht am besten: *"Ueber Erfolg oder Misserfolg von Gemma 4 entscheidet allein die Benutzerfreundlichkeit ... nicht die Benchmark-Ergebnisse."* Eine Woche nach der Veroeffentlichung reift das Oekosystem noch heran, doch die Richtung ist klar -- Google hat im Bereich offener Modelle endlich seinen Rhythmus gefunden.
