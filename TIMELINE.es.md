[English](TIMELINE.md) | **Español** | [Português](TIMELINE.pt.md) | [日本語](TIMELINE.ja.md) | [한국어](TIMELINE.ko.md) | [Deutsch](TIMELINE.de.md) | [Français](TIMELINE.fr.md) | [Türkçe](TIMELINE.tr.md) | [繁體中文](TIMELINE.zh-TW.md) | [简体中文](TIMELINE.zh-CN.md) | [Русский](TIMELINE.ru.md) | [العربية](TIMELINE.ar.md)

---

# Google Gemma 4: investigacion completa desde la filtracion hasta el fenomeno viral

**Google Gemma 4 se lanzo oficialmente el 2 de abril de 2026, marcando el mayor salto generacional en la historia de la familia Gemma.** Esta generacion adopta por primera vez la **licencia open source Apache 2.0** (todas las versiones anteriores de Gemma usaban licencias restrictivas), ofrece 4 tamanhos de modelo (E2B, E4B, 26B MoE, 31B Dense), soporta de forma nativa texto, imagen, video y audio, y amplía la ventana de contexto hasta un maximo de **256K tokens**. En el benchmark de matematicas AIME 2026, el modelo 31B paso del 20.8% de Gemma 3 a un impresionante **89.2%**; la capacidad de programacion (LiveCodeBench) salto del 29.1% al 80.0%, senalando la transicion de Gemma de "utilizable" a "capaz de competir con los mejores modelos del mundo". En las primeras 48 horas, Ollama registro mas de 207,000 descargas, y para el 10 de abril las descargas acumuladas superaron los **400 millones**.

---

## Linea temporal completa de la serie Gemma

Para comprender la importancia de Gemma 4, es necesario repasar primero la trayectoria de toda la serie. Desde principios de 2024, Google ha iterado la familia Gemma con un ritmo de entre seis meses y un anho, con mejoras significativas en arquitectura, modalidades y grado de apertura en cada generacion.

**Gemma 1 (21 de febrero de 2024)** fue la primera familia de modelos de pesos abiertos de Google orientada a desarrolladores, disponible en dos escalas de parametros: 2B y 7B, construida sobre la misma base tecnologica que Gemini. Dos meses despues, el 9 de abril, se lanzo **CodeGemma** (2B/7B), especializado en generacion de codigo.

**Gemma 2 (27 de junio de 2024)** se lanzo oficialmente tras su presentacion previa en Google I/O 2024 (14 de mayo), ampliando la escala a 9B y 27B parametros e introduciendo Grouped Query Attention (GQA) y una ventana de contexto de 80,000 tokens. El 31 de julio se anadio la variante 2B junto con ShieldGemma, un modelo de evaluacion de seguridad. Mas adelante ese mismo anho se publicaron el modelo de vision-lenguaje PaliGemma y su version mejorada PaliGemma 2.

**Gemma 3 (12 de marzo de 2025)** logro varios avances clave: **la primera introduccion de capacidades multimodales** (texto + imagen como entrada), una ampliacion de la ventana de contexto de 8K a **128K tokens**, soporte para **mas de 140 idiomas** y cuatro tamanhos: 1B, 4B, 12B y 27B. Alcanzo un Elo de 1338 en LMArena, superando a muchos modelos de mayor tamanho. En Google I/O 2025 (22 de mayo del mismo anho), Google presento **Gemma 3n** (E2B/E4B), optimizado para dispositivos en el borde, introduciendo la innovacion tecnica **Per-Layer Embeddings (PLE)** que desempenha un papel importante en Gemma 4.

| Generacion | Fecha de lanzamiento | Intervalo desde la anterior | Avance clave |
|------------|---------------------|-----------------------------|--------------|
| Gemma 1 | 2024-02-21 | — | Primer modelo de pesos abiertos |
| Gemma 2 | 2024-06-27 | ~4 meses | 27B parametros, GQA |
| Gemma 3 | 2025-03-12 | ~8.5 meses | Multimodal, contexto 128K |
| Gemma 3n | 2025-05-22 | ~2 meses (subversion) | Optimizacion edge, PLE |
| Gemma 4 | 2026-04-02 | ~12.5 meses | Apache 2.0, MoE, 256K, audio |

---

## La filtracion de "significant-otter" y las senales previas al lanzamiento

Aproximadamente una semana antes del lanzamiento oficial de Gemma 4, una serie de filtraciones e indicios ya habían generado expectativa en la comunidad.

**28-29 de marzo de 2026**: en LMSYS Chatbot Arena aparecio un modelo anonimo con el nombre en clave **"significant-otter"**. Cuando los usuarios preguntaron por su identidad, el modelo respondio directamente: *"I am Gemma 4, a large language model developed by Google DeepMind."* Los usuarios del subreddit r/LocalLLaMA fueron los primeros en detectar esta filtracion, observando que el modelo respondia rapido, superaba pruebas de capacidad basicas y no era un modelo dedicado a razonamiento. La informacion filtrada tambien sugeria la existencia de variantes Dense de 2B y 4B, asi como un **modelo MoE de 120B/15B-active** (que hasta la fecha no se ha lanzado oficialmente). El evento fue ampliamente cubierto por barnacle.ai, KuCoin News, multiples newsletters de IA y discusiones en Reddit.

**Finales de marzo - principios de abril**: la coleccion "Gemma models family" de Google en Hugging Face recibio actualizaciones, un patron identico al observado antes de los lanzamientos de Gemma 2 y Gemma 3, lo que fue senalado por observadores de modelos de la comunidad como indicio de un lanzamiento inminente.

**2 de abril en la madrugada (horas antes del lanzamiento)**: el CEO de Google DeepMind, **Demis Hassabis**, publico en X **cuatro emojis de diamante (💎💎💎💎)**, seguido por **Logan Kilpatrick**, responsable de Google AI Studio y la API de Gemini, quien publico una unica palabra: **"Gemma."** Ambas publicaciones fueron ampliamente interpretadas por la comunidad como una cuenta regresiva, desatando una oleada de discusiones previas al lanzamiento.

---

## Diseno arquitectonico y especificaciones tecnicas de los cuatro modelos

Gemma 4 es una familia de modelos basada en Transformer, derivada de la **investigacion de Gemini 3**, que emplea un mecanismo de atencion hibrido (alternando atencion de ventana deslizante local y atencion global de contexto completo) e introduce varias innovaciones arquitectonicas de vanguardia.

**Resumen de especificaciones de los modelos:**

| Modelo | Arquitectura | Parametros totales | Parametros efectivos/activos | Capas | Ventana de contexto | Modalidades |
|--------|-------------|-------------------|----------------------------|-------|--------------------|----|
| E2B | Dense + PLE | 5.1B | 2.3B | 35 | 128K | Texto, imagen, video, **audio** |
| E4B | Dense + PLE | 8B | 4.5B | 42 | 128K | Texto, imagen, video, **audio** |
| 26B A4B | MoE | 25.2B | 3.8B | 30 | 256K | Texto, imagen, video |
| 31B | Dense | 30.7B | 30.7B | 60 | 256K | Texto, imagen, video |

El 26B A4B es el **primer modelo MoE (Mixture of Experts) de la serie Gemma**. Cada capa contiene 128 expertos, de los cuales se activan 8 por token mas 1 experto compartido, lo que resulta en solo ~3.8B parametros activos durante la inferencia, con una velocidad similar a la de un modelo Dense de 4B.

**Las principales innovaciones arquitectonicas incluyen:** Per-Layer Embeddings (PLE), que proporciona una senhal de condicionamiento independiente a nivel de token para cada capa del decodificador, en lugar de concentrar toda la informacion en un unico embedding inicial; Shared KV Cache, que permite a las ultimas N capas reutilizar los estados clave-valor de capas anteriores para ahorrar memoria; configuracion dual de RoPE, con RoPE estandar en las capas de ventana deslizante y RoPE escalado (p-RoPE) en las capas globales para soportar contextos mas largos; y Unified Keys and Values para optimizar la memoria en contextos largos. El codificador visual soporta relaciones de aspecto variables y un presupuesto configurable de tokens (70 a 1,120 tokens por imagen). El codificador de audio (solo E2B/E4B) esta basado en una arquitectura Conformer al estilo USM, con soporte para entradas de audio de hasta 30 segundos. El vocabulario comprende **262K tokens**, soporta **mas de 140 idiomas** (mas de 35 listos para usar), utiliza GeGLU como funcion de activacion y RMSNorm para la normalizacion.

**En cuanto a funcionalidades destacadas**, Gemma 4 soporta un modo de pensamiento configurable (mediante el token `<|think|>` puede generar cadenas de razonamiento interno de mas de 4,000 tokens), llamadas a funciones y uso de herramientas de forma nativa, salida JSON estructurada, system prompts nativos (primera vez en la serie Gemma con soporte para el rol `system`), flujos de trabajo de agentes con planificacion multi-paso, deteccion y localizacion de objetos (devolviendo coordenadas de bounding boxes en formato JSON nativo), analisis de documentos/PDF, OCR multilingue, comprension de graficos y reconocimiento de escritura manuscrita.

---

## Resultados en benchmarks: un salto de rendimiento generacional

El rendimiento de Gemma 4 en los principales benchmarks es verdaderamente impresionante, especialmente en comparacion con Gemma 3 27B, donde practicamente todas las metricas muestran **mejoras del doble o incluso mayores**. A continuacion se presentan los resultados oficiales publicados en la model card (version instruction-tuned, con modo de pensamiento activado):

| Benchmark | 31B | 26B A4B | E4B | E2B | Gemma 3 27B |
|-----------|-----|---------|-----|-----|-------------|
| MMLU Pro | **85.2%** | 82.6% | 69.4% | 60.0% | 67.6% |
| AIME 2026 | **89.2%** | 88.3% | 42.5% | 37.5% | 20.8% |
| GPQA Diamond | **84.3%** | 82.3% | 58.6% | 43.4% | 42.4% |
| LiveCodeBench v6 | **80.0%** | 77.1% | 52.0% | 44.0% | 29.1% |
| Codeforces ELO | **2150** | 1718 | 940 | 633 | 110 |
| MMMU Pro (vision) | **76.9%** | 73.8% | 52.6% | 44.2% | 49.7% |
| MATH-Vision | **85.6%** | 82.4% | 59.5% | 52.4% | 46.0% |
| τ2-bench (Agent) | **76.9%** | 68.2% | 42.2% | 24.5% | 16.2% |
| Arena AI Text Elo | **1452 (#3)** | 1441 (#6) | — | — | 1365 |

Varias mejoras resultan particularmente notables: la capacidad matematica (AIME) paso del 20.8% al 89.2%, una **mejora de 68.4 puntos porcentuales**; la capacidad de programacion (LiveCodeBench) mejoro 50.9 puntos porcentuales; la capacidad como agente (τ2-bench) mejoro mas de 60 puntos porcentuales; y el ELO en Codeforces paso de 110 a 2150, un **crecimiento de aproximadamente 20 veces**. El modelo 31B se posiciono como el **numero 3 entre los modelos abiertos** en la tabla de Arena AI Text (numero 1 entre los modelos abiertos de EE.UU.).

Cabe senalar que la model card oficial utiliza **MMLU Pro** (en lugar del clasico MMLU) y **LiveCodeBench/Codeforces ELO** (en lugar de HumanEval) como metricas de evaluacion principales; las puntuaciones del MMLU clasico y HumanEval no se reportan en los materiales oficiales. Un articulo comparativo de terceros (arXiv 2604.07035, 8 de abril de 2026) analizo las compensaciones entre precision y eficiencia de los modelos de razonamiento Dense vs. MoE de Gemma 4, Phi-4 y Qwen3. Hasta la fecha, **Google no ha publicado un informe tecnico formal de Gemma 4**.

---

## Cronograma de disponibilidad multiplataforma: una cobertura ecosistemica sin precedentes desde el primer dia

La estrategia de lanzamiento de Gemma 4 es excepcional en la historia de los modelos open source: **practicamente todas las principales herramientas y plataformas de IA lo soportaron el mismo 2 de abril**, lo que refleja una profunda coordinacion previa de Google con sus socios del ecosistema.

**Plataformas y herramientas disponibles desde el primer dia (2 de abril):**

- **Hugging Face**: todas las variantes subidas bajo el namespace `google/gemma-4-*`; para el 10 de abril, el modelo 31B acumulaba mas de 1.33 millones de descargas, el 26B mas de 1.05 millones, y la comunidad habia creado mas de 1,156 modelos etiquetados como gemma4
- **Google AI Studio / Gemini API**: 31B y 26B MoE disponibles desde el primer dia para experimentacion y llamadas API
- **Vertex AI**: soporte para endpoints auto-desplegados y fine-tuning; Cloud Run permite despliegue en GPUs NVIDIA RTX PRO 6000
- **Kaggle**: pesos del modelo disponibles para descarga desde el primer dia, con el lanzamiento simultaneo del "Gemma 4 Good Challenge"
- **Ollama**: disponible bajo el nombre `gemma4` con 17 etiquetas de modelo; para el 10 de abril las descargas superaban **1.8 millones**
- **LM Studio**: pagina dedicada en lmstudio.ai/models/gemma-4, con las cuatro variantes disponibles
- **NVIDIA NIM/NeMo**: prototipado gratuito + soporte de fine-tuning con NeMo Automodel + checkpoints cuantizados NVFP4
- **llama.cpp, vLLM, MLX, SGLang, Unsloth, Baseten, Keras, Docker**: todos con soporte desde el primer dia

**Proveedores de API de terceros que se sumaron el 2-3 de abril:** OpenRouter (31B con precio de $0.14/M tokens de entrada, $0.40/M tokens de salida), Together AI, Fireworks AI, Replicate, y a traves de los proveedores de inferencia de Hugging Face: Featherless AI, Scaleway, OVHcloud, entre otros.

**Plataformas importantes que al 10 de abril aun no soportaban Gemma 4:** **Groq** (la comunidad envio una solicitud de funcionalidad el 3 de abril sin resultado aun), **AWS Bedrock** (solo lista Gemma 3; Gemma 4 requiere despliegue auto-gestionado via SageMaker), **Azure AI Foundry** (igualmente solo soporta Gemma 3, requiere despliegue manual).

---

## Explosion de interes comunitario y panorama de discusion multiplataforma

El interes en redes sociales por Gemma 4 siguio una curva clara de tres fases: **"anticipacion por filtración -> explosion del lanzamiento -> evaluacion en profundidad"**.

**Primera fase: periodo de anticipacion (28 de marzo - 1 de abril).** La filtracion de "significant-otter" en LMSYS Arena genero debate primero en r/LocalLLaMA, extendiendose luego a X/Twitter y newsletters de IA. Los cuatro diamantes de Demis Hassabis y la publicacion de una sola palabra de Logan Kilpatrick avivaron aun mas la expectativa.

**Segunda fase: periodo de explosion (2-4 de abril).** El dia del lanzamiento, la publicacion principal en Hacker News, *"Google releases Gemma 4 open models"*, recibio mas de **1,306 votos positivos** y alcanzo la portada en multiples ocasiones. La puntuacion de actividad rastreada por AINews en 12 subreddits y 544 cuentas de Twitter alcanzo los **3,412 puntos**. En 48 horas, Ollama registro mas de 207,000 descargas. La demostracion publicada por **Georgi Gerganov (@ggerganov)**, creador de llama.cpp, mostrando procesamiento de video en tiempo real con Gemma 4 26B A4B Q8_0 en un M2 Ultra a **300 t/s**, se convirtio en la demostracion tecnica mas viral.

**Tercera fase: periodo de evaluacion en profundidad (4-10 de abril).** La comunidad paso a la fase de despliegue real y pruebas comparativas. En r/LocalLLaMA surgieron numerosas publicaciones practicas, incluyendo recomendaciones de parametros de cuantizacion para "Gemma 4 en 16 GB de VRAM", experimentos de cuantizacion de KV cache con TurboQuant, herramientas de fine-tuning multimodal en Apple Silicon (que obtuvieron 152 votos en HN), entre otros. Una demostracion de IA de audio y video en tiempo real con Gemma E2B en un M3 Pro genero atencion simultanea en Reddit y HN.

**En la comunidad china**, multiples publicaciones de alto interes en Zhihu discutieron Gemma 4 en profundidad. Xinzhiyuan titulo su articulo *"31B arrasa con los gigantes 20 veces mayores"*. Un tester reconocido como "respondedor destacado en temas de grandes modelos" concluyo que la calidad del 31B es comparable a DeepSeek V3.2, alcanzando la misma calidad de salida con solo el **65% de los tokens** de Qwen3.5-27B, pero con una **estabilidad de razonamiento significativamente inferior a Qwen3.5** (solo 1 de todas las preguntas de prueba mantuvo consistencia en 3 ejecuciones, frente a 8 en Qwen3.5). Ademas, el hecho de que **Gemma 4 fuera jailbreakeado por Heretic v1.2.0 en apenas 90 minutos** tras el lanzamiento (divergencia KL de solo 0.1522, practicamente sin perdida de capacidad) genero un amplio debate en Zhihu sobre las limitaciones fundamentales de la seguridad en IA.

---

## Elogios y criticas: las dos caras de la evaluacion comunitaria

**Cinco aspectos altamente valorados por la comunidad:** La licencia Apache 2.0 fue ampliamente considerada como "el cambio individual mas importante", eliminando la friccion legal empresarial que habia afectado a Gemma 1-3; la **eficiencia de parametros** resulto impresionante: el 31B compite con modelos de mas de 200B, y el 26B MoE alcanza una calidad cercana al 31B con solo 3.8B parametros activos, calificado como "la mejor relacion inteligencia/parametro disponible"; las capacidades de despliegue en el borde permiten ejecutar el E2B con 2 GB de memoria, siendo "la primera vez que usuarios con VRAM insuficiente pueden ejecutar localmente un modelo de uso diario"; la amplitud de cobertura ecosistemica desde el primer dia no tiene precedentes; y la mejora de rendimiento respecto a Gemma 3 fue calificada por la comunidad como "esto no es una mejora incremental, es un modelo completamente diferente".

**Las principales criticas se centraron en los siguientes puntos:** La velocidad de inferencia MoE fue inferior a lo esperado: el 26B A4B solo alcanzo ~11 t/s en una RTX 5060 Ti, mientras que Qwen 3.5 35B-A3B logra mas de 60 t/s, con una sobrecarga de enrutamiento MoE significativa; **la cadena de herramientas de fine-tuning presento problemas al inicio**: PEFT no podia manejar las capas Gemma4ClippableLinear, los datos de texto puro requerian mm_token_type_ids, etc.; la comunidad expreso decepcion porque el modelo MoE de 120B rumoreado no se materializo; que la modalidad de audio se limitara a los modelos pequenhos (E2B/E4B) y no al 26B/31B se considero una omision; y persistieron problemas de estabilidad de razonamiento y alucinaciones (un benchmark de botanica obtuvo solo 2.5/5 incluso con busqueda aumentada). La critica del fundador de Redis, **antirez**, en HN genero amplia discusion: *"Presentar las puntuaciones ELO como metrica principal de benchmark es muy enganoso. El modelo grande Dense de Gemma 4 no parece superar a Qwen 3.5 27B Dense en la mayoria de los benchmarks."*

**Consenso en comparaciones con principales competidores:** La comparacion con **Qwen 3.5** fue el tema mas discutido: en benchmarks ambos estan muy cerca; Qwen 3.5 lleva una ligera ventaja en MMLU Pro (86.1% vs 85.2%) y GPQA Diamond, mientras que Gemma 4 lidera en AIME y Codeforces; sin embargo, Qwen ofrece mayor velocidad de inferencia y mayor fiabilidad en tareas de agente. Un comentarista de HN lo resumio asi: "Gemma 4 se siente mejor, Qwen 3.5 funciona mejor". Frente a **Llama 4**, Gemma 4 tiene claras ventajas en apertura de licencia (Apache 2.0 vs el limite de 700M MAU de Llama) y flexibilidad de despliegue (desde telefonos hasta estaciones de trabajo vs solo nivel servidor para Llama). Frente a **DeepSeek V3.2**, los testers de Zhihu consideraron que la calidad de Gemma 4 31B es "comparable" pero con menor coste en parametros. Es destacable que el **modelo 31B, con muchos menos parametros totales que sus rivales, se situa a la par de Kimi K2.5 (744B-A40B) y GLM-5 (1T-A32B) como uno de los mejores modelos abiertos del mundo**.

---

## Conclusion: Gemma 4 redefine el panorama competitivo de los modelos abiertos

Gemma 4 no es solo una actualizacion tecnica, sino un giro fundamental en la estrategia de IA open source de Google. De licencias restrictivas a Apache 2.0, de solo texto a cuatro modalidades, de una unica arquitectura Dense a una linea dual Dense + MoE: el efecto acumulado de estos cambios convierte a Gemma 4 en el lanzamiento de modelo abierto mas destacado de 2026 hasta la fecha. **La verdadera innovacion no reside en ninguna tecnica arquitectonica individual, sino en la combinacion magistral de tecnicas conocidas como PLE, Shared KV Cache, p-RoPE y MoE con 128 expertos pequenhos**, como senalo un analista tecnico en Zhihu: "Cada truco por separado no es nuevo, pero la combinacion es realmente poderosa." El analisis de Sebastian Raschka confirmo este punto: la arquitectura del 31B apenas cambio respecto a Gemma 3, y el salto de rendimiento proviene principalmente de mejoras en la receta de entrenamiento y los datos.

De cara al futuro, la comunidad sigue esperando tres cosas: si el modelo MoE de 120B+ rumoreado se lanzara, cuando mejorara la estabilidad de la cadena de herramientas de fine-tuning, y cuando llegara la integracion nativa en las principales plataformas cloud como AWS Bedrock y Azure. El juicio de Nathan Lambert quiza sea el mas preciso: *"El exito o fracaso de Gemma 4 depende completamente de la facilidad de uso... no de las puntuaciones en benchmarks."* A solo una semana del lanzamiento, el ecosistema aun esta madurando, pero la direccion es clara: Google finalmente ha encontrado su ritmo en el terreno de los modelos abiertos.
