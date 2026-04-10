[English](TIMELINE.md) | [Español](TIMELINE.es.md) | [Português](TIMELINE.pt.md) | [日本語](TIMELINE.ja.md) | [한국어](TIMELINE.ko.md) | [Deutsch](TIMELINE.de.md) | **Français** | [Türkçe](TIMELINE.tr.md) | [繁體中文](TIMELINE.zh-TW.md) | [简体中文](TIMELINE.zh-CN.md) | [Русский](TIMELINE.ru.md) | [العربية](TIMELINE.ar.md)

---

# Google Gemma 4 : de la fuite au succes viral -- enquete approfondie

**Google Gemma 4, lance officiellement le 2 avril 2026, represente le plus grand saut generationnel de la serie Gemma a ce jour.** Cette generation adopte pour la premiere fois la **licence open source Apache 2.0** (les versions precedentes de Gemma utilisaient toutes des licences restrictives), propose 4 tailles de modeles (E2B, E4B, 26B MoE, 31B Dense), prend en charge nativement quatre modalites -- texte, image, video et audio -- et offre une fenetre de contexte pouvant atteindre **256K tokens**. Sur le benchmark mathematique AIME 2026, le modele 31B passe de 20,8 % pour Gemma 3 a **89,2 %**, et les capacites en programmation (LiveCodeBench) bondissent de 29,1 % a 80,0 %, marquant la transition de Gemma d'un statut "utilisable" a celui de "concurrent serieux face aux meilleurs LLM". En seulement 48 heures apres sa publication, Ollama a enregistre plus de 207 000 telechargements, et au 10 avril, le nombre cumule de telechargements a depasse les **400 millions**.

---

## Chronologie complete de l'evolution de la serie Gemma

Pour comprendre la portee de Gemma 4, il faut d'abord retracer le parcours de toute la serie. Depuis debut 2024, Google itere la serie Gemma a un rythme d'environ six mois a un an, chaque generation apportant des ameliorations significatives en termes d'architecture, de modalites et de degre d'ouverture.

**Gemma 1 (21 fevrier 2024)** est la premiere serie de modeles a poids ouverts de Google destinee aux developpeurs, proposant deux tailles de parametres -- 2B et 7B -- partageant le meme socle technique que Gemini. Deux mois plus tard, le 9 avril, **CodeGemma**, dedie a la generation de code, est publie (2B/7B).

**Gemma 2 (27 juin 2024)**, annonce lors de Google I/O 2024 (14 mai) avant son lancement officiel, etend l'echelle des parametres a 9B et 27B, introduit le Grouped-Query Attention (GQA) et une fenetre de contexte de 80 000 tokens. Le 31 juillet, une variante 2B et le modele d'evaluation de securite ShieldGemma viennent completer l'offre. Plus tard dans l'annee, le modele vision-langage PaliGemma et sa version amelioree PaliGemma 2 sont publies.

**Gemma 3 (12 mars 2025)** realise plusieurs avancees majeures : **introduction des capacites multimodales pour la premiere fois** (entree texte + image), extension de la fenetre de contexte de 8K a **128K tokens**, prise en charge de **plus de 140 langues**, et quatre tailles disponibles -- 1B, 4B, 12B et 27B. Sur LMArena, il atteint 1338 Elo, surpassant de nombreux modeles bien plus grands. Lors de Google I/O 2025, le 22 mai, Google presente **Gemma 3n** (E2B/E4B), optimise pour les appareils en peripherie, introduisant l'innovation technique **Per-Layer Embeddings (PLE)** qui jouera un role central dans Gemma 4.

| Generation | Date de sortie | Intervalle | Avancee cle |
|------------|---------------|------------|-------------|
| Gemma 1 | 2024-02-21 | -- | Premier modele a poids ouverts |
| Gemma 2 | 2024-06-27 | ~4 mois | 27B parametres, GQA |
| Gemma 3 | 2025-03-12 | ~8,5 mois | Multimodal, contexte 128K |
| Gemma 3n | 2025-05-22 | ~2 mois (sous-version) | Optimise pour l'edge, PLE |
| Gemma 4 | 2026-04-02 | ~12,5 mois | Apache 2.0, MoE, 256K, audio |

---

## La fuite "significant-otter" et les signaux avant le lancement

Environ une semaine avant la sortie officielle de Gemma 4, une serie de fuites et d'indices avait deja seme l'agitation dans la communaute.

**28-29 mars 2026** -- Un modele anonyme portant le nom de code **"significant-otter"** apparait sur le LMSYS Chatbot Arena. Lorsque des utilisateurs l'interrogent sur son identite, le modele repond directement : *"I am Gemma 4, a large language model developed by Google DeepMind."* Les utilisateurs du subreddit r/LocalLLaMA sont les premiers a reperer cette fuite, notant la rapidite de reponse du modele, sa reussite aux tests de capacites de base et le fait qu'il ne s'agit pas d'un modele specialise en raisonnement. Les informations filtrees suggerent egalement l'existence de variantes 2B et 4B Dense ainsi que d'un **modele MoE de 120B/15B actifs** (qui n'a toujours pas ete officiellement publie a ce jour). Cet evenement est largement couvert par barnacle.ai, KuCoin News, plusieurs newsletters IA et des discussions sur Reddit.

**Fin mars -- debut avril** -- La collection "Gemma models family" de Google sur Hugging Face est mise a jour -- un schema identique a celui observe avant les lancements de Gemma 2 et Gemma 3, signale par les observateurs communautaires comme un indice de sortie imminente.

**2 avril au petit matin (quelques heures avant le lancement)** -- Le PDG de Google DeepMind, **Demis Hassabis**, publie sur X **quatre emojis diamant** (quatre diamants), suivi d'un post d'un seul mot par **Logan Kilpatrick**, responsable de Google AI Studio et de l'API Gemini : **"Gemma."** Ces deux publications sont largement interpretees par la communaute comme un compte a rebours avant le lancement, declenchant une vague intense de discussions pre-lancement.

---

## Architecture et specifications techniques des quatre modeles

Gemma 4 est une famille de modeles basee sur Transformer, issue des **travaux de recherche de Gemini 3**, utilisant un mecanisme d'attention hybride (alternant attention locale a fenetre glissante et attention globale a contexte complet) et introduisant plusieurs innovations architecturales de pointe.

**Vue d'ensemble des specifications :**

| Modele | Architecture | Parametres totaux | Parametres effectifs/actifs | Couches | Fenetre de contexte | Modalites |
|--------|-------------|-------------------|---------------------------|---------|--------------------|-----------| 
| E2B | Dense + PLE | 5,1B | 2,3B | 35 | 128K | Texte, image, video, **audio** |
| E4B | Dense + PLE | 8B | 4,5B | 42 | 128K | Texte, image, video, **audio** |
| 26B A4B | MoE | 25,2B | 3,8B | 30 | 256K | Texte, image, video |
| 31B | Dense | 30,7B | 30,7B | 60 | 256K | Texte, image, video |

Le 26B A4B est le **premier modele MoE (Mixture-of-Experts) de la serie Gemma**, avec 128 experts par couche, 8 experts actives par token plus 1 expert partage. En inference, seuls environ 3,8B parametres sont actives, pour une vitesse d'execution proche d'un modele Dense 4B.

**Les innovations architecturales cles comprennent :** Per-Layer Embeddings (PLE), qui fournit a chaque couche du decodeur un signal conditionnel independant au niveau des tokens, plutot que de concentrer toutes les informations dans un seul embedding initial ; Shared KV Cache, ou les N dernieres couches reutilisent les etats cle-valeur des couches precedentes pour economiser la memoire ; une configuration Dual RoPE, avec un RoPE standard dans les couches a fenetre glissante et un RoPE a echelle proportionnelle (p-RoPE) dans les couches globales pour prendre en charge des contextes plus longs ; et Unified Keys and Values pour optimiser la memoire en contexte long. L'encodeur visuel prend en charge les rapports d'aspect variables et un budget de tokens configurable (de 70 a 1120 tokens par image). L'encodeur audio (uniquement E2B/E4B) repose sur une architecture Conformer de type USM, prenant en charge des entrees audio d'une duree maximale de 30 secondes. Le vocabulaire comprend **262K tokens**, avec la prise en charge de **plus de 140 langues** (35+ utilisables directement). La fonction d'activation est GeGLU et la normalisation utilise RMSNorm.

**En ce qui concerne les fonctionnalites distinctives**, Gemma 4 prend en charge un mode de reflexion configurable (via le token `<|think|>`, capable de generer des chaines de raisonnement interne de plus de 4 000 tokens), l'appel de fonctions natif et l'utilisation d'outils, la sortie JSON structuree, les prompts systeme natifs (premiere prise en charge du role `system` dans la serie Gemma), les workflows d'agents avec planification multi-etapes, la detection et la localisation d'objets (retour natif de coordonnees de bounding box au format JSON), l'analyse de documents/PDF, l'OCR multilingue, la comprehension de graphiques et la reconnaissance de l'ecriture manuscrite.

---

## Resultats aux benchmarks : un bond de performance generationnel

Les performances de Gemma 4 sur les principaux benchmarks sont remarquables, en particulier comparees a celles de Gemma 3 27B -- presque chaque indicateur affiche **un doublement, voire une amelioration encore plus importante**. Voici les resultats officiels publies dans les fiches techniques des modeles (versions instruction-tuned, mode de reflexion active) :

| Benchmark | 31B | 26B A4B | E4B | E2B | Gemma 3 27B |
|-----------|-----|---------|-----|-----|-------------|
| MMLU Pro | **85,2 %** | 82,6 % | 69,4 % | 60,0 % | 67,6 % |
| AIME 2026 | **89,2 %** | 88,3 % | 42,5 % | 37,5 % | 20,8 % |
| GPQA Diamond | **84,3 %** | 82,3 % | 58,6 % | 43,4 % | 42,4 % |
| LiveCodeBench v6 | **80,0 %** | 77,1 % | 52,0 % | 44,0 % | 29,1 % |
| Codeforces ELO | **2150** | 1718 | 940 | 633 | 110 |
| MMMU Pro (vision) | **76,9 %** | 73,8 % | 52,6 % | 44,2 % | 49,7 % |
| MATH-Vision | **85,6 %** | 82,4 % | 59,5 % | 52,4 % | 46,0 % |
| tau2-bench (Agent) | **76,9 %** | 68,2 % | 42,2 % | 24,5 % | 16,2 % |
| Arena AI Texte Elo | **1452 (#3)** | 1441 (#6) | -- | -- | 1365 |

Plusieurs progressions sont particulierement frappantes : les capacites mathematiques (AIME) passent de 20,8 % a 89,2 %, soit **une hausse de 68,4 points de pourcentage** ; la programmation (LiveCodeBench) progresse de 50,9 points ; les capacites agentiques (tau2-bench) progressent de plus de 60 points ; le Codeforces ELO passe de 110 a 2150, soit une **multiplication par environ 20**. Le modele 31B se classe **3e parmi les modeles ouverts** sur le classement Arena AI Texte (1er parmi les modeles ouverts americains).

Il convient de noter que les fiches techniques officielles utilisent **MMLU Pro** (et non le MMLU classique) ainsi que **LiveCodeBench/Codeforces ELO** (et non HumanEval) comme indicateurs principaux d'evaluation ; les scores MMLU classique et HumanEval ne sont pas mentionnes dans les documents officiels. Un article comparatif tiers (arXiv 2604.07035, 8 avril 2026) analyse les compromis precision-efficacite entre Gemma 4, Phi-4 et Qwen3 pour les modeles de raisonnement Dense et MoE. A ce jour, **Google n'a pas encore publie de rapport technique officiel pour Gemma 4**.

---

## Chronologie des deploiements multi-plateformes : une couverture ecosystemique au jour 1 sans precedent

La strategie de lancement de Gemma 4 est rare dans l'histoire des modeles open source -- **quasiment tous les principaux outils et plateformes IA ont assure leur prise en charge le meme jour, le 2 avril**, temoignant d'une coordination approfondie entre Google et ses partenaires ecosystemiques avant la publication.

**Plateformes et outils disponibles des le 2 avril :**

- **Hugging Face** : toutes les variantes uploadees dans l'espace de noms `google/gemma-4-*` ; au 10 avril, le modele 31B totalise 1,33 million+ de telechargements, le 26B plus de 1,05 million, et la communaute a cree 1 156+ modeles tagges gemma4
- **Google AI Studio / Gemini API** : les modeles 31B et 26B MoE disponibles immediatement pour l'experimentation et les appels API
- **Vertex AI** : prise en charge des endpoints auto-deployes et du fine-tuning ; Cloud Run permet le deploiement sur GPU NVIDIA RTX PRO 6000
- **Kaggle** : poids du modele disponibles au telechargement le jour meme ; lancement simultane du "Gemma 4 Good Challenge"
- **Ollama** : propose 17 tags de modeles sous le nom `gemma4` ; au 10 avril, le nombre de telechargements atteint **1,8 million+**
- **LM Studio** : page dediee aux modeles sur lmstudio.ai/models/gemma-4, les quatre variantes entierement disponibles
- **NVIDIA NIM/NeMo** : prototypage gratuit + fine-tuning NeMo Automodel + checkpoints quantifies NVFP4
- **llama.cpp, vLLM, MLX, SGLang, Unsloth, Baseten, Keras, Docker** : tous disponibles des le premier jour

**Fournisseurs d'API tiers disponibles les 2-3 avril :** OpenRouter (tarification du 31B a 0,14 $/M tokens en entree, 0,40 $/M tokens en sortie), Together AI, Fireworks AI, Replicate, ainsi que Featherless AI, Scaleway, OVHcloud et d'autres accessibles via les inference providers de Hugging Face.

**Plateformes majeures ne prenant toujours pas en charge Gemma 4 au 10 avril :** **Groq** (demande de fonctionnalite soumise par la communaute le 3 avril, mais non implementee), **AWS Bedrock** (seul Gemma 3 est repertorie ; Gemma 4 necessite un deploiement auto-heberge via SageMaker), **Azure AI Foundry** (egalement limite a Gemma 3 ; deploiement manuel requis).

---

## Explosion de l'engouement communautaire et panorama des discussions multi-plateformes

Le buzz de Gemma 4 sur les reseaux sociaux dessine une courbe en trois phases bien distinctes : **"anticipation via les fuites -> explosion au lancement -> evaluations approfondies"**.

**Phase 1 : periode d'anticipation (28 mars -- 1er avril).** La fuite de "significant-otter" sur LMSYS Arena suscite d'abord des discussions sur r/LocalLLaMA, puis se propage sur X/Twitter et dans les newsletters IA. Les quatre emojis diamant de Demis Hassabis et le post d'un seul mot de Logan Kilpatrick attisent encore davantage les attentes.

**Phase 2 : explosion (2-4 avril).** Le jour du lancement, le fil principal sur Hacker News intitule *"Google releases Gemma 4 open models"* recueille **plus de 1 306 upvotes** et atteint la premiere page a plusieurs reprises. Le score d'activite mesure par AINews a travers 12 sous-sections et 544 comptes Twitter atteint **3 412 points**. En 48 heures, les telechargements Ollama depassent les 207 000. La demonstration par **Georgi Gerganov (@ggerganov)**, createur de llama.cpp, du Gemma 4 26B A4B Q8_0 traitant de la video en temps reel a **300 t/s** sur un M2 Ultra devient la vitrine technique la plus virale.

**Phase 3 : evaluations approfondies (4-10 avril).** La communaute passe au deploiement reel et aux tests comparatifs. r/LocalLLaMA voit affluer de nombreux retours d'experience, notamment des recommandations de parametres de quantification pour "Gemma 4 avec 16 Go de VRAM", des experimentations TurboQuant de quantification du KV cache, et des outils de fine-tuning multimodal sur Apple Silicon (152 upvotes sur HN). Une demonstration d'IA audio-video en temps reel utilisant Gemma E2B sur un M3 Pro attire l'attention simultanement sur Reddit et HN.

**Du cote de la communaute sinophone**, plusieurs publications populaires sur Zhihu analysent Gemma 4 en profondeur. XinZhiYuan titre son article *"le 31B ecrase des modeles 20 fois plus gros"*. Un contributeur reconnu sur le sujet des LLM conclut ses tests ainsi : le 31B offre une qualite comparable a DeepSeek V3.2, atteignant la meme qualite de sortie avec seulement **65 % des tokens de Qwen3.5-27B**, mais avec une **stabilite du raisonnement nettement inferieure a Qwen3.5** (seul 1 test sur l'ensemble donne des resultats coherents sur 3 executions, contre 8 pour Qwen3.5). Par ailleurs, le fait que **Gemma 4 ait ete jailbreake par Heretic v1.2.0 en seulement 90 minutes apres sa sortie** (divergence KL de seulement 0,1522, soit une perte de capacites quasi nulle) a provoque sur Zhihu un vaste debat sur les limites fondamentales de la securite de l'IA.

---

## Eloges et critiques : les deux faces de l'evaluation communautaire

**Cinq aspects largement salues par la communaute :** La licence Apache 2.0 est unanimement consideree comme "le changement individuel le plus important", eliminant les frictions juridiques en entreprise qui pesaient sur Gemma 1-3 ; l'**efficacite parametrique** est impressionnante -- le 31B rivalise avec des modeles de 200B+ parametres, le 26B MoE avec seulement 3,8B parametres actifs s'approche de la qualite du 31B, qualifie de "meilleur ratio intelligence/parametres disponible" ; les capacites de deploiement en peripherie permettent au E2B de fonctionner dans 2 Go de memoire, "permettant pour la premiere fois aux utilisateurs avec peu de VRAM de faire tourner un modele quotidiennement utilisable en local" ; l'ampleur de la couverture ecosystemique au jour 1 est sans precedent ; la progression des performances par rapport a Gemma 3 est qualifiee par la communaute de "ce n'est pas une amelioration incrementale, c'est un modele completement different".

**Les principales critiques portent sur les points suivants :** La vitesse d'inference MoE est plus lente qu'attendu -- le 26B A4B n'atteint qu'environ 11 t/s sur une RTX 5060 Ti, tandis que Qwen 3.5 35B-A3B depasse les 60 t/s, avec un overhead significatif du routage MoE ; **la chaine d'outils de fine-tuning posait des problemes au lancement** -- PEFT ne gerait pas les couches Gemma4ClippableLinear, les donnees texte pur necessitaient des mm_token_type_ids, etc. ; la communaute exprime sa deception face a la non-publication du modele MoE de 120B mentionne dans les rumeurs ; le fait que la modalite audio soit reservee aux petits modeles (E2B/E4B) et non aux 26B/31B est percu comme un oubli ; des problemes de stabilite du raisonnement et d'hallucinations -- un benchmark botanique n'obtient que 2,5/5 meme avec la recherche augmentee. La critique du fondateur de Redis, **antirez**, sur HN suscite un large debat : *"Presenter les scores ELO comme indicateur principal de benchmark est tres trompeur. Le grand modele Dense Gemma 4 ne semble pas depasser Qwen 3.5 27B Dense sur la plupart des benchmarks."*

**Consensus sur les comparaisons avec les principaux concurrents :** La comparaison avec **Qwen 3.5** est le sujet le plus debattu -- les benchmarks sont proches, Qwen 3.5 etant legerement en tete sur MMLU Pro (86,1 % contre 85,2 %) et GPQA Diamond, Gemma 4 menant sur AIME et Codeforces, mais Qwen offrant une inference plus rapide et une meilleure fiabilite sur les taches agentiques. Un commentateur de HN resume : "Gemma 4 donne une meilleure impression, Qwen 3.5 est plus agreable a utiliser." Face a **Llama 4**, Gemma 4 presente des avantages nets en termes d'ouverture de licence (Apache 2.0 contre la limite de 700M MAU de Llama) et de flexibilite de deploiement (du telephone au poste de travail contre un deploiement uniquement serveur pour Llama). Par rapport a **DeepSeek V3.2**, les testeurs de Zhihu estiment que le Gemma 4 31B offre une qualite "equivalente" mais a un cout parametrique moindre. Fait notable, **le modele 31B, avec un nombre total de parametres bien inferieur a ses concurrents, se classe aux cotes de Kimi K2.5 (744B-A40B) et GLM-5 (1T-A32B) parmi les meilleurs modeles ouverts au monde**.

---

## Conclusion : Gemma 4 redefinit le paysage concurrentiel des modeles ouverts

Gemma 4 n'est pas seulement une mise a niveau technique : c'est un virage fondamental dans la strategie open source de Google en matiere d'IA. Le passage d'une licence restrictive a Apache 2.0, du texte seul a quatre modalites, d'une architecture exclusivement Dense a une double approche Dense + MoE -- l'effet cumule de ces changements fait de Gemma 4 l'evenement de publication de modele ouvert le plus remarque de 2026 a ce jour. **La veritable innovation ne reside pas dans une technique architecturale isolee, mais dans la combinaison subtile de techniques connues -- PLE, Shared KV Cache, p-RoPE, MoE a 128 micro-experts** -- comme le souligne un analyste technique sur Zhihu : "Chaque astuce prise individuellement n'est pas nouvelle, mais la combinaison est veritablement puissante." L'analyse de Sebastian Raschka confirme ce constat -- l'architecture du 31B a peu change par rapport a Gemma 3, le bond de performance provenant principalement d'ameliorations dans les recettes d'entrainement et les donnees.

En regardant vers l'avenir, la communaute attend encore trois choses : la publication eventuelle du modele MoE de 120B+ evoque dans les rumeurs, l'amelioration de la stabilite de la chaine d'outils de fine-tuning, et l'arrivee de l'integration native sur les principales plateformes cloud comme AWS Bedrock et Azure. Le jugement de Nathan Lambert est peut-etre le plus juste : *"Le succes ou l'echec de Gemma 4 depend entierement de la facilite d'utilisation... pas des scores aux benchmarks."* Une semaine seulement apres sa sortie, l'ecosysteme est encore en cours de maturation, mais la direction est claire -- Google a enfin trouve son rythme dans le domaine des modeles ouverts.
