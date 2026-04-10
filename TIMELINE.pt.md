[English](TIMELINE.md) | [Español](TIMELINE.es.md) | **Português** | [日本語](TIMELINE.ja.md) | [한국어](TIMELINE.ko.md) | [Deutsch](TIMELINE.de.md) | [Français](TIMELINE.fr.md) | [Türkçe](TIMELINE.tr.md) | [繁體中文](TIMELINE.zh-TW.md) | [简体中文](TIMELINE.zh-CN.md) | [Русский](TIMELINE.ru.md) | [العربية](TIMELINE.ar.md)

---

# Google Gemma 4: Investigacao Completa, do Vazamento ao Sucesso Explosivo

**O Google Gemma 4 foi lancado oficialmente em 2 de abril de 2026, representando o maior salto geracional da serie Gemma ate o momento.** Esta geracao adota pela primeira vez a **licenca open source Apache 2.0** (todas as versoes anteriores do Gemma utilizavam licencas restritivas), oferece 4 tamanhos de modelo (E2B, E4B, 26B MoE, 31B Dense), suporte nativo a quatro modalidades — texto, imagem, video e audio — e janela de contexto expandida ate **256K tokens**. No benchmark de matematica AIME 2026, o modelo 31B saltou de 20,8% no Gemma 3 para **89,2%**, e a capacidade de programacao (LiveCodeBench) subiu de 29,1% para 80,0%, marcando a transicao do Gemma de "utilizavel" para "capaz de competir com os melhores modelos de grande porte". Nas primeiras 48 horas, o Ollama registrou mais de 207 mil downloads, e ate 10 de abril o total acumulado ja ultrapassava **400 milhoes de downloads**.

---

## Linha do Tempo Completa da Evolucao da Serie Gemma

Para compreender a importancia do Gemma 4, e preciso revisitar a trajetoria de toda a serie. Desde o inicio de 2024, o Google vem iterando a serie Gemma num ritmo de aproximadamente seis meses a um ano, com cada geracao trazendo melhorias significativas em arquitetura, modalidades e grau de abertura.

**Gemma 1 (21 de fevereiro de 2024)** foi a primeira serie de modelos com pesos abertos do Google voltada para desenvolvedores, disponibilizada em dois tamanhos de parametros — 2B e 7B — utilizando a mesma base tecnica do Gemini. Dois meses depois, em 9 de abril, foi lancado o **CodeGemma** (2B/7B), focado em geracao de codigo.

**Gemma 2 (27 de junho de 2024)** foi lancado oficialmente apos a previa no Google I/O 2024 (14 de maio), com escalas de parametros expandidas para 9B e 27B, introducao de Grouped Query Attention (GQA) e janela de contexto de 80 mil tokens. Em 31 de julho, foi adicionada a variante 2B e o modelo de avaliacao de seguranca ShieldGemma. Mais tarde naquele ano, o modelo de linguagem visual PaliGemma e sua versao atualizada PaliGemma 2 foram lancados sucessivamente.

**Gemma 3 (12 de marco de 2025)** alcancou multiplos avancos fundamentais: **introducao da capacidade multimodal pela primeira vez** (entrada de texto + imagem), janela de contexto ampliada drasticamente de 8K para **128K tokens**, suporte a **mais de 140 idiomas** e quatro tamanhos — 1B, 4B, 12B, 27B. No LMArena, alcancou 1338 Elo, superando o desempenho de muitos modelos maiores. No Google I/O 2025, em 22 de maio do mesmo ano, o Google lancou o **Gemma 3n** (E2B/E4B), otimizado para dispositivos de borda, introduzindo a inovacao tecnica **Per-Layer Embeddings (PLE)** que viria a desempenhar um papel importante no Gemma 4.

| Geracao | Data de Lancamento | Intervalo | Avancos Principais |
|---------|-------------------|-----------|-------------------|
| Gemma 1 | 2024-02-21 | — | Primeiro modelo com pesos abertos |
| Gemma 2 | 2024-06-27 | ~4 meses | 27B parametros, GQA |
| Gemma 3 | 2025-03-12 | ~8,5 meses | Multimodal, contexto 128K |
| Gemma 3n | 2025-05-22 | ~2 meses (sub-versao) | Otimizacao para edge, PLE |
| Gemma 4 | 2026-04-02 | ~12,5 meses | Apache 2.0, MoE, 256K, audio |

---

## O Vazamento "significant-otter" e os Sinais na Vespera do Lancamento

Cerca de uma semana antes do lancamento oficial do Gemma 4, uma serie de vazamentos e indicios ja causava repercussao na comunidade.

**28-29 de marco de 2026** — um modelo anonimo com o codinome **"significant-otter"** apareceu no LMSYS Chatbot Arena. Quando usuarios questionaram sua identidade, o modelo respondeu diretamente: *"I am Gemma 4, a large language model developed by Google DeepMind."* Usuarios do r/LocalLLaMA no Reddit foram os primeiros a identificar o vazamento, observando que o modelo tinha respostas rapidas, passava em testes de capacidade basica e nao era um modelo especializado em raciocinio. As informacoes vazadas tambem sugeriam a existencia de variantes Dense 2B e 4B e um **modelo MoE de 120B/15B-active** (este modelo maior ainda nao foi lancado oficialmente ate hoje). O evento foi amplamente coberto pelo barnacle.ai, KuCoin News, diversos boletins de IA e discussoes no Reddit.

**Final de marco a inicio de abril** — a colecao "Gemma models family" do Google no Hugging Face recebeu atualizacoes — exatamente o mesmo padrao observado antes dos lancamentos do Gemma 2 e Gemma 3, sinalizado por observadores da comunidade como indicativo de lancamento iminente.

**Madrugada de 2 de abril (horas antes do lancamento)** — o CEO do Google DeepMind, **Demis Hassabis**, publicou no X **quatro emojis de diamante** (quatro diamantes), seguido por **Logan Kilpatrick**, responsavel pelo Google AI Studio e Gemini API, que postou uma unica palavra: **"Gemma."** Essas duas publicacoes foram amplamente interpretadas pela comunidade como sinais de contagem regressiva para o lancamento, desencadeando uma onda de discussoes pre-lancamento.

---

## Design de Arquitetura e Especificacoes Tecnicas dos Quatro Modelos

O Gemma 4 e uma familia de modelos baseada em Transformer, derivada das **pesquisas do Gemini 3**, utilizando mecanismos de atencao hibridos (alternando entre atencao de janela deslizante local e atencao global de contexto completo) e introduzindo diversas inovacoes arquiteturais de ponta.

**Visao Geral das Especificacoes dos Modelos:**

| Modelo | Arquitetura | Parametros Totais | Parametros Efetivos/Ativos | Camadas | Janela de Contexto | Modalidades |
|--------|-------------|-------------------|---------------------------|---------|-------------------|-------------|
| E2B | Dense + PLE | 5,1B | 2,3B | 35 | 128K | Texto, Imagem, Video, **Audio** |
| E4B | Dense + PLE | 8B | 4,5B | 42 | 128K | Texto, Imagem, Video, **Audio** |
| 26B A4B | MoE | 25,2B | 3,8B | 30 | 256K | Texto, Imagem, Video |
| 31B | Dense | 30,7B | 30,7B | 60 | 256K | Texto, Imagem, Video |

O 26B A4B e o **primeiro modelo MoE (Mixture of Experts) da serie Gemma**, com 128 especialistas por camada, ativando 8 especialistas mais 1 especialista compartilhado por token, utilizando efetivamente apenas cerca de 3,8B parametros durante a inferencia, com velocidade de execucao proxima a de um modelo Dense 4B.

**As principais inovacoes arquiteturais incluem:** Per-Layer Embeddings (PLE), que fornece sinais condicionais independentes em nivel de token para cada camada do decodificador, em vez de consolidar todas as informacoes em um unico embedding inicial; Shared KV Cache, que permite que as N camadas posteriores reutilizem o estado de chaves e valores das camadas anteriores para economizar memoria; configuracao Dual RoPE, que usa RoPE padrao nas camadas de janela deslizante e RoPE escalado (p-RoPE) nas camadas globais para suportar contextos mais longos; e Unified Keys and Values para otimizar a memoria em contextos longos. O codificador visual suporta proporcoes variaveis e orcamento configuravel de tokens (70 a 1120 tokens/imagem), enquanto o codificador de audio (apenas E2B/E4B) e baseado na arquitetura Conformer no estilo USM, suportando entradas de audio de ate 30 segundos. O vocabulario tem **262K tokens**, com suporte a **mais de 140 idiomas** (mais de 35 prontos para uso), funcao de ativacao GeGLU e normalizacao RMSNorm.

**Em termos de funcionalidades especiais**, o Gemma 4 suporta modo de pensamento configuravel (gerando cadeias de raciocinio interno com mais de 4000 tokens atraves do token `<|think|>`), chamada de funcoes nativa e uso de ferramentas, saida estruturada em JSON, prompt de sistema nativo (primeira vez na serie Gemma com suporte ao papel `system`), fluxos de trabalho de agente com planejamento em multiplas etapas, deteccao e localizacao de objetos (retornando coordenadas de bounding box nativamente em formato JSON), analise de documentos/PDF, OCR multilinguue, compreensao de graficos e reconhecimento de escrita manual.

---

## Desempenho em Benchmarks: Um Salto de Performance Geracional

O desempenho do Gemma 4 nos principais benchmarks e verdadeiramente impressionante, especialmente em comparacao com o Gemma 3 27B, com quase todos os indicadores apresentando **melhorias que dobraram ou ate mais**. A seguir estao as metricas oficiais divulgadas nos model cards (versoes instruction-tuned, com modo de pensamento ativado):

| Benchmark | 31B | 26B A4B | E4B | E2B | Gemma 3 27B |
|-----------|-----|---------|-----|-----|-------------|
| MMLU Pro | **85,2%** | 82,6% | 69,4% | 60,0% | 67,6% |
| AIME 2026 | **89,2%** | 88,3% | 42,5% | 37,5% | 20,8% |
| GPQA Diamond | **84,3%** | 82,3% | 58,6% | 43,4% | 42,4% |
| LiveCodeBench v6 | **80,0%** | 77,1% | 52,0% | 44,0% | 29,1% |
| Codeforces ELO | **2150** | 1718 | 940 | 633 | 110 |
| MMMU Pro (Visao) | **76,9%** | 73,8% | 52,6% | 44,2% | 49,7% |
| MATH-Vision | **85,6%** | 82,4% | 59,5% | 52,4% | 46,0% |
| t2-bench (Agent) | **76,9%** | 68,2% | 42,2% | 24,5% | 16,2% |
| Arena AI Texto Elo | **1452 (#3)** | 1441 (#6) | — | — | 1365 |

Algumas melhorias sao particularmente notaveis: a capacidade matematica (AIME) saltou de 20,8% para 89,2%, uma **melhoria de 68,4 pontos percentuais**; a capacidade de programacao (LiveCodeBench) melhorou 50,9 pontos percentuais; a capacidade de agente (t2-bench) melhorou mais de 60 pontos percentuais; e o Codeforces ELO subiu de 110 para 2150, um **crescimento de aproximadamente 20 vezes**. O modelo 31B ficou em **3.o lugar entre modelos abertos** no ranking Arena AI Texto (1.o lugar entre modelos abertos dos EUA).

Vale destacar que os model cards oficiais utilizam **MMLU Pro** (e nao o MMLU classico) e **LiveCodeBench/Codeforces ELO** (e nao HumanEval) como metricas principais de avaliacao; as pontuacoes do MMLU classico e HumanEval nao foram reportadas nos materiais oficiais. Um artigo comparativo de terceiros (arXiv 2604.07035, 8 de abril de 2026) analisou as compensacoes entre precisao e eficiencia de modelos de linguagem com raciocinio Dense vs. MoE para Gemma 4, Phi-4 e Qwen3. Ate o momento, **o Google ainda nao publicou um relatorio tecnico formal do Gemma 4**.

---

## Cronograma de Disponibilidade Multiplataforma: Cobertura de Ecossistema sem Precedentes no Dia do Lancamento

A estrategia de lancamento do Gemma 4 e rara na historia dos modelos open source — **praticamente todas as principais ferramentas e plataformas de IA implementaram suporte no mesmo dia, 2 de abril**, refletindo a profunda coordenacao do Google com parceiros do ecossistema antes do lancamento.

**Plataformas e ferramentas disponiveis ja no dia do lancamento, 2 de abril:**

- **Hugging Face**: Todas as variantes foram carregadas sob o namespace `google/gemma-4-*`; ate 10 de abril, o modelo 31B acumulou mais de 1,33 milhao de downloads, o 26B mais de 1,05 milhao, e a comunidade ja havia criado mais de 1.156 modelos com a tag gemma4
- **Google AI Studio / Gemini API**: 31B e 26B MoE disponiveis imediatamente para experimentacao e chamadas de API
- **Vertex AI**: Suporte a endpoints auto-implantados e fine-tuning, com o Cloud Run permitindo implantacao em GPUs NVIDIA RTX PRO 6000
- **Kaggle**: Pesos do modelo disponiveis para download no mesmo dia, com lancamento simultaneo do "Gemma 4 Good Challenge"
- **Ollama**: Disponivel sob o nome `gemma4` com 17 tags de modelo; ate 10 de abril, o total de downloads alcancou **mais de 1,8 milhao**
- **LM Studio**: Pagina dedicada ao modelo em lmstudio.ai/models/gemma-4, com todas as quatro variantes disponiveis
- **NVIDIA NIM/NeMo**: Prototipagem gratuita + suporte a fine-tuning via NeMo Automodel + checkpoints quantizados em NVFP4
- **llama.cpp, vLLM, MLX, SGLang, Unsloth, Baseten, Keras, Docker**: Todos com suporte no dia do lancamento

**Provedores de API terceirizados que adicionaram suporte em 2-3 de abril:** OpenRouter (31B precificado a $0,14/M tokens de entrada, $0,40/M tokens de saida), Together AI, Fireworks AI, Replicate, e atraves de provedores de inferencia do Hugging Face: Featherless AI, Scaleway, OVHcloud, entre outros.

**Plataformas importantes que ate 10 de abril ainda nao suportavam o Gemma 4:** **Groq** (solicitacao de funcionalidade submetida pela comunidade em 3 de abril, mas ainda nao implementada), **AWS Bedrock** (lista apenas Gemma 3; Gemma 4 requer implantacao auto-hospedada via SageMaker), **Azure AI Foundry** (tambem suporta apenas Gemma 3, exigindo implantacao manual).

---

## Explosao de Popularidade na Comunidade e Panorama de Discussoes Multiplataforma

A repercussao do Gemma 4 nas redes sociais seguiu uma curva nitida de tres fases: **"aquecimento por vazamento, explosao no lancamento, avaliacoes aprofundadas"**.

**Primeira fase: Periodo de aquecimento (28 de marco - 1.o de abril).** O vazamento do "significant-otter" no LMSYS Arena gerou discussoes iniciais no r/LocalLLaMA, espalhando-se em seguida para o X/Twitter e boletins de noticias sobre IA. Os quatro emojis de diamante de Demis Hassabis e o post de uma unica palavra de Logan Kilpatrick intensificaram ainda mais as expectativas.

**Segunda fase: Periodo de explosao (2-4 de abril).** No dia do lancamento, o post principal no Hacker News *"Google releases Gemma 4 open models"* recebeu **mais de 1.306 upvotes** e chegou a primeira pagina varias vezes. A pontuacao de atividade do AINews, monitorando 12 subreddits e 544 contas do Twitter, alcancou **3.412 pontos**. Em 48 horas, o Ollama registrou mais de 207 mil downloads. A demonstracao publicada por **Georgi Gerganov (@ggerganov)**, criador do llama.cpp, mostrando o Gemma 4 26B A4B Q8_0 processando video em tempo real a **300 t/s** num M2 Ultra, tornou-se a demonstracao tecnica com maior potencial viral.

**Terceira fase: Periodo de avaliacoes aprofundadas (4-10 de abril).** A comunidade passou a fase de implantacao pratica e testes comparativos. O r/LocalLLaMA foi inundado com posts praticos, incluindo recomendacoes de parametros de quantizacao para "Gemma 4 com 16 GB de VRAM", experimentos de quantizacao de KV cache com TurboQuant, e ferramentas de fine-tuning multimodal para Apple Silicon (que receberam 152 upvotes no HN). Uma demonstracao de IA de audio e video em tempo real usando Gemma E2B num M3 Pro gerou atencao simultanea no Reddit e no HN.

**Na comunidade chinesa**, varios posts populares no Zhihu discutiram o Gemma 4 em profundidade. O Xinzhiyuan publicou a materia com o titulo *"31B destroi gigantes 20 vezes maiores"*. A conclusao de um "respondedor destaque em topicos de grandes modelos" foi que o 31B tem qualidade comparavel ao DeepSeek V3.2, alcancando a mesma qualidade de saida usando apenas **65% dos tokens** do Qwen3.5-27B, mas com **estabilidade de raciocinio significativamente inferior ao Qwen3.5** (apenas 1 de todas as questoes de teste manteve consistencia em 3 execucoes, contra 8 do Qwen3.5). Alem disso, o fato de o **Gemma 4 ter sido jailbroken pelo Heretic v1.2.0 em apenas 90 minutos** (divergencia KL de apenas 0,1522, praticamente sem perda de capacidade) gerou ampla discussao no Zhihu sobre as limitacoes fundamentais da seguranca em IA.

---

## Elogios e Criticas: Os Dois Lados da Avaliacao da Comunidade

**Cinco aspectos altamente reconhecidos pela comunidade:** A licenca Apache 2.0 foi amplamente considerada a "mudanca individual mais importante", eliminando o atrito juridico corporativo que assombrava o Gemma 1-3; a **eficiencia de parametros** e impressionante — o 31B compete com modelos de 200B+, e o 26B MoE com apenas 3,8B parametros ativos se aproxima da qualidade do 31B, sendo chamado de "melhor relacao inteligencia/parametro disponivel"; a capacidade de implantacao em edge possibilita a execucao do E2B em 2 GB de memoria, "pela primeira vez permitindo que usuarios com VRAM insuficiente executem localmente um modelo utilizavel no dia a dia"; a amplitude da cobertura de ecossistema no primeiro dia foi sem precedentes; e a melhoria de desempenho em relacao ao Gemma 3 foi descrita pela comunidade como "isto nao e uma melhoria incremental, e um modelo completamente diferente".

**As principais criticas concentraram-se nos seguintes pontos:** A velocidade de inferencia MoE ficou abaixo do esperado — o 26B A4B alcanca apenas cerca de 11 t/s numa RTX 5060 Ti, enquanto o Qwen 3.5 35B-A3B atinge mais de 60 t/s, com overhead significativo no roteamento MoE; **a cadeia de ferramentas de fine-tuning nos primeiros dias apresentou problemas** — o PEFT nao conseguia lidar com as camadas Gemma4ClippableLinear, dados de texto puro exigiam mm_token_type_ids, entre outros; a comunidade expressou desapontamento com a nao disponibilizacao do rumoreado modelo MoE de 120B; o fato da modalidade de audio estar limitada aos modelos menores (E2B/E4B) e nao ao 26B/31B foi considerado uma omissao; e problemas de estabilidade de raciocinio e alucinacoes — um benchmark de botanica registrou apenas 2,5/5 pontos mesmo com busca aumentada ativada. A critica de **antirez**, criador do Redis, no HN gerou ampla discussao: *"Apresentar scores de ELO como metrica principal de benchmark e muito enganoso. O grande modelo Dense do Gemma 4 parece nao superar o Qwen 3.5 27B Dense na maioria dos benchmarks."*

**Consenso nas comparacoes com os principais concorrentes:** A comparacao com o **Qwen 3.5** foi o topico mais discutido — nos benchmarks, ambos estao proximos, com o Qwen 3.5 ligeiramente a frente no MMLU Pro (86,1% vs 85,2%) e GPQA Diamond, enquanto o Gemma 4 lidera no AIME e Codeforces; porem, o Qwen e mais rapido na inferencia e mais confiavel em tarefas de agente, com um comentarista do HN resumindo: "O Gemma 4 parece melhor, o Qwen 3.5 funciona melhor". Em comparacao com o **Llama 4**, o Gemma 4 tem vantagens claras em abertura de licenca (Apache 2.0 vs limite de 700M MAU do Llama) e flexibilidade de implantacao (de celulares a estacoes de trabalho vs apenas servidores no caso do Llama). Em comparacao com o **DeepSeek V3.2**, testadores do Zhihu consideraram a qualidade do Gemma 4 31B "equivalente", mas com menor custo de parametros. Notavelmente, **o modelo 31B, com muito menos parametros totais que seus rivais, esta empatado com o Kimi K2.5 (744B-A40B) e o GLM-5 (1T-A32B) como um dos melhores modelos abertos do mundo**.

---

## Conclusao: O Gemma 4 Redefiniu o Cenario Competitivo dos Modelos Abertos

O Gemma 4 nao e apenas uma atualizacao tecnica, mas uma mudanca fundamental na estrategia de IA open source do Google. De licenca restritiva para Apache 2.0, de texto puro para quatro modalidades, de arquitetura Dense unica para a dupla via Dense + MoE — o efeito cumulativo dessas mudancas fez do Gemma 4 o lancamento de modelo aberto mais notavel de 2026 ate agora. **A verdadeira inovacao nao reside em nenhuma tecnica arquitetural isolada, mas na combinacao engenhosa de tecnicas conhecidas como PLE, Shared KV Cache, p-RoPE e MoE com 128 pequenos especialistas**, como observou um analista tecnico no Zhihu: "Cada truque individualmente nao e novo, mas a combinacao e realmente poderosa." A analise de Sebastian Raschka tambem confirma isto — a arquitetura do 31B e praticamente identica a do Gemma 3, e o salto de desempenho veio principalmente de melhorias na receita de treinamento e nos dados.

Olhando para o futuro, a comunidade ainda aguarda tres coisas: se o rumoreado modelo MoE de 120B+ sera lancado, quando a estabilidade da cadeia de ferramentas de fine-tuning sera melhorada, e quando a integracao nativa em plataformas de nuvem como AWS Bedrock e Azure estara disponivel. A avaliacao de Nathan Lambert e talvez a mais precisa: *"O sucesso ou fracasso do Gemma 4 depende inteiramente da facilidade de uso... nao dos scores de benchmark."* Apenas uma semana apos o lancamento, o ecossistema ainda esta amadurecendo, mas a direcao ja e clara — o Google finalmente encontrou seu ritmo no espaco dos modelos abertos.
