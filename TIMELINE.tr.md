[English](TIMELINE.md) | [Español](TIMELINE.es.md) | [Português](TIMELINE.pt.md) | [日本語](TIMELINE.ja.md) | [한국어](TIMELINE.ko.md) | [Deutsch](TIMELINE.de.md) | [Français](TIMELINE.fr.md) | **Türkçe** | [繁體中文](TIMELINE.zh-TW.md) | [简体中文](TIMELINE.zh-CN.md) | [Русский](TIMELINE.ru.md) | [العربية](TIMELINE.ar.md)

---

# Google Gemma 4: Sızıntıdan Viral Patlamaya Kapsamlı Bir Derinlemesine Araştırma

**Google Gemma 4, 2 Nisan 2026'da resmi olarak yayınlandı ve Gemma serisinin bugüne kadarki en büyük nesil atılımını temsil ediyor.** Bu nesil ilk kez **Apache 2.0 açık kaynak lisansını** benimsiyor (önceki tüm Gemma sürümleri kısıtlayıcı lisans kullanıyordu), 4 farklı model boyutu (E2B, E4B, 26B MoE, 31B Dense) sunuyor, metin, görüntü, video ve ses olmak üzere dört modaliteyi doğal olarak destekliyor ve bağlam penceresi **256K token**'a kadar genişletilmiş durumda. AIME 2026 matematik benchmark'ında 31B model, Gemma 3'ün %20,8'inden **%89,2**'ye fırladı; kodlama yeteneği (LiveCodeBench) %29,1'den %80,0'a yükseldi -- bu da Gemma'nın "kullanılabilir" aşamasından "en üst düzey büyük modellerle rekabet edebilir" yeni bir aşamaya geçtiğinin işareti. Yayınlanmasından yalnızca 48 saat içinde Ollama indirme sayısı 207.000'i aştı ve 10 Nisan itibarıyla toplam indirme sayısı **400 milyonu** geçti.

---

## Gemma Serisinin Tam Evrim Zaman Çizelgesi

Gemma 4'ün önemini kavramak için öncelikle tüm serinin gelişim sürecini incelemek gerekiyor. Google, 2024 yılının başından itibaren yaklaşık altı aydan bir yıla kadar olan aralıklarla Gemma serisini yineleyerek her nesilde mimari, modalite ve açıklık düzeyinde önemli yükseltmeler gerçekleştirdi.

**Gemma 1 (21 Şubat 2024)**, Google'ın geliştiricilere yönelik ilk açık ağırlıklı model serisidir. 2B ve 7B olmak üzere iki parametre ölçeğinde sunulmuş olup Gemini ile aynı teknik temeli paylaşır. İki ay sonra, 9 Nisan'da, kod üretimine odaklanan **CodeGemma** (2B/7B) yayınlandı.

**Gemma 2 (27 Haziran 2024)**, Google I/O 2024'te (14 Mayıs) duyurulduktan sonra resmi olarak yayınlandı. Parametre ölçeği 9B ve 27B'ye genişletildi, Grouped Query Attention (GQA) ve 80.000 token bağlam penceresi tanıtıldı. 31 Temmuz'da 2B varyantı ve güvenlik değerlendirme modeli ShieldGemma eklendi. Aynı yılın ilerleyen dönemlerinde görsel-dil modeli PaliGemma ve geliştirilmiş sürümü PaliGemma 2 art arda yayınlandı.

**Gemma 3 (12 Mart 2025)** birçok kritik atılım gerçekleştirdi: **İlk kez çoklu modalite desteği** (metin + görüntü girişi) sağlandı, bağlam penceresi 8K'dan **128K token**'a büyük ölçüde genişletildi, **140'tan fazla dil** desteklendi ve 1B, 4B, 12B, 27B olmak üzere dört boyut sunuldu. LMArena'da 1338 Elo'ya ulaşarak birçok daha büyük modeli geride bıraktı. Aynı yılın 22 Mayıs'ındaki Google I/O 2025'te Google, uç cihazlar için optimize edilmiş **Gemma 3n** (E2B/E4B) modelini yayınladı ve sonradan Gemma 4'te önemli bir rol oynayacak olan **Per-Layer Embeddings (PLE)** teknik yeniliğini tanıttı.

| Nesil | Yayın Tarihi | Önceki Nesilden Aralık | Temel Atılım |
|-------|-------------|----------------------|-------------|
| Gemma 1 | 2024-02-21 | -- | İlk açık ağırlıklı model |
| Gemma 2 | 2024-06-27 | ~4 ay | 27B parametre, GQA |
| Gemma 3 | 2025-03-12 | ~8,5 ay | Çoklu modalite, 128K bağlam |
| Gemma 3n | 2025-05-22 | ~2 ay (alt sürüm) | Uç cihaz optimizasyonu, PLE |
| Gemma 4 | 2026-04-02 | ~12,5 ay | Apache 2.0, MoE, 256K, ses |

---

## "significant-otter" Sızıntısı ve Yayın Öncesi Gecenin Sinyalleri

Gemma 4'ün resmi yayınından yaklaşık bir hafta önce, bir dizi sızıntı ve ipucu toplulukta dalgalanmalara yol açmıştı.

**28-29 Mart 2026**, LMSYS Chatbot Arena'da **"significant-otter"** kod adlı anonim bir model ortaya çıktı. Kullanıcılar kimliğini sorguladığında model doğrudan yanıt verdi: *"I am Gemma 4, a large language model developed by Google DeepMind."* Reddit r/LocalLLaMA topluluğu bu sızıntıyı ilk fark edenler oldu; modelin hızlı yanıt verdiğini, temel yetenek testlerini geçtiğini ve özellikle bir muhakeme (reasoning) modeli olmadığını belirlediler. Sızıntı bilgileri ayrıca 2B, 4B Dense varyantlarının ve bir **120B/15B-active MoE modelinin** varlığına işaret ediyordu (bu büyük model bugüne kadar resmi olarak yayınlanmadı). Bu olay barnacle.ai, KuCoin News, çeşitli yapay zeka bültenleri ve Reddit tartışmalarında geniş çapta haberleştirildi.

**Mart sonu - Nisan başı**, Hugging Face'te Google'ın "Gemma models family" koleksiyonu güncellendi -- bu durum Gemma 2 ve Gemma 3 yayınlarından önceki kalıpla tamamen örtüşüyordu ve topluluk model gözlemcileri tarafından yaklaşan bir yayının sinyali olarak işaretlendi.

**2 Nisan sabahının erken saatleri (yayından birkaç saat önce)**, Google DeepMind CEO'su **Demis Hassabis** X'te **dört elmas emojisi (💎💎💎💎)** paylaştı, ardından Google AI Studio ve Gemini API sorumlusu **Logan Kilpatrick** tek kelimelik bir gönderi yaptı: **"Gemma."** Bu iki paylaşım topluluk tarafından geniş çapta yayın geri sayım sinyali olarak yorumlandı ve yoğun bir yayın öncesi tartışma dalgası başlattı.

---

## Dört Modelin Mimari Tasarımı ve Teknik Özellikleri

Gemma 4, **Gemini 3 araştırma çıktılarından** türetilen Transformer tabanlı bir model ailesidir. Hibrit dikkat mekanizması (yerel kayan pencere dikkati ile küresel tam bağlam dikkatini dönüşümlü kullanan) benimsemekte ve birçok ileri düzey mimari yenilik içermektedir.

**Model Özellikleri Genel Bakış:**

| Model | Mimari | Toplam Parametre | Etkin/Aktif Parametre | Katman | Bağlam Penceresi | Modalite |
|-------|--------|-----------------|----------------------|--------|-----------------|---------|
| E2B | Dense + PLE | 5,1B | 2,3B | 35 | 128K | Metin, Görüntü, Video, **Ses** |
| E4B | Dense + PLE | 8B | 4,5B | 42 | 128K | Metin, Görüntü, Video, **Ses** |
| 26B A4B | MoE | 25,2B | 3,8B | 30 | 256K | Metin, Görüntü, Video |
| 31B | Dense | 30,7B | 30,7B | 60 | 256K | Metin, Görüntü, Video |

Burada 26B A4B, **Gemma serisinin ilk MoE (Mixture of Experts) modeli** olup her katmanda 128 uzman barındırır; her token için 8 uzman artı 1 paylaşımlı uzman etkinleştirilir ve çıkarım sırasında yalnızca yaklaşık 3,8B parametre aktif olur, böylece çalışma hızı bir 4B Dense modeline yaklaşır.

**Temel mimari yenilikler şunlardır:** Per-Layer Embeddings (PLE), tüm bilgiyi tek bir gömmeye (embedding) sıkıştırmak yerine her kod çözücü katmana bağımsız token düzeyinde koşullu sinyaller sağlar. Shared KV Cache, son N katmanın önceki katmanların anahtar-değer durumlarını yeniden kullanmasını sağlayarak bellek tasarrufu sunar. Çift RoPE yapılandırması, kayan pencere katmanlarında standart RoPE, küresel katmanlarda ise daha uzun bağlamı desteklemek için ölçeklendirilmiş RoPE (p-RoPE) kullanır. Unified Keys and Values, uzun bağlam bellek kullanımını optimize eder. Görüntü kodlayıcı, değişken en-boy oranlarını ve yapılandırılabilir token bütçesini (görüntü başına 70 ila 1120 token) destekler. Ses kodlayıcı (yalnızca E2B/E4B) USM tarzı Conformer mimarisine dayanır ve en fazla 30 saniyelik ses girişini destekler. Sözlük boyutu **262K token** olup **140'tan fazla dili** destekler (kutudan çıkar çıkmaz 35+ dil), aktivasyon fonksiyonu GeGLU ve normalizasyon RMSNorm'dur.

**Öne çıkan yetenekler açısından**, Gemma 4 yapılandırılabilir düşünme modunu (`<|think|>` token'ı ile 4000+ token'lık dahili muhakeme zincirleri oluşturma), doğal fonksiyon çağırma ve araç kullanımını, yapılandırılmış JSON çıktısını, doğal sistem istemi desteğini (Gemma serisinde ilk kez `system` rolü destekleniyor), çok adımlı planlama ile Agent iş akışlarını, nesne algılama ve konumlandırmayı (JSON formatında sınırlayıcı kutu koordinatları döndürme), belge/PDF ayrıştırmayı, çok dilli OCR'ı, grafik anlama ve el yazısı tanımayı destekler.

---

## Benchmark Performansı: Nesil Atlatan Bir Performans Sıçraması

Gemma 4'ün çeşitli ana akım benchmark'lardaki performansı son derece etkileyici; özellikle Gemma 3 27B ile karşılaştırıldığında hemen hemen her metrikte **iki katına ve hatta daha büyük oranlarda iyileşme** sağlanmış durumda. Aşağıda resmi model kartında yayınlanan metrikler yer almaktadır (instruction-tuned sürüm, düşünme modu etkin):

| Benchmark | 31B | 26B A4B | E4B | E2B | Gemma 3 27B |
|-----------|-----|---------|-----|-----|-------------|
| MMLU Pro | **%85,2** | %82,6 | %69,4 | %60,0 | %67,6 |
| AIME 2026 | **%89,2** | %88,3 | %42,5 | %37,5 | %20,8 |
| GPQA Diamond | **%84,3** | %82,3 | %58,6 | %43,4 | %42,4 |
| LiveCodeBench v6 | **%80,0** | %77,1 | %52,0 | %44,0 | %29,1 |
| Codeforces ELO | **2150** | 1718 | 940 | 633 | 110 |
| MMMU Pro (Görsel) | **%76,9** | %73,8 | %52,6 | %44,2 | %49,7 |
| MATH-Vision | **%85,6** | %82,4 | %59,5 | %52,4 | %46,0 |
| tau2-bench (Agent) | **%76,9** | %68,2 | %42,2 | %24,5 | %16,2 |
| Arena AI Metin Elo | **1452 (#3)** | 1441 (#6) | -- | -- | 1365 |

Birkaç iyileşme özellikle dikkat çekici: Matematik yeteneği (AIME) %20,8'den %89,2'ye fırladı, **68,4 puanlık artış**; kodlama yeteneği (LiveCodeBench) 50,9 puan arttı; Agent yeteneği (tau2-bench) 60 puanın üzerinde arttı; Codeforces ELO 110'dan 2150'ye yükseldi, yaklaşık **20 kat artış**. 31B model, Arena AI metin sıralamasında **açık modeller arasında 3. sırada** (ABD açık modelleri arasında 1. sırada) yer aldı.

Dikkat çekici bir nokta olarak, resmi model kartı ana değerlendirme metrikleri olarak (klasik MMLU yerine) **MMLU Pro** ve (HumanEval yerine) **LiveCodeBench/Codeforces ELO** kullanmıştır; klasik MMLU ve HumanEval puanları resmi materyallerde raporlanmamıştır. Üçüncü taraf bir karşılaştırma makalesi (arXiv 2604.07035, 8 Nisan 2026) Gemma 4, Phi-4 ve Qwen3 üzerinde Dense ve MoE muhakeme dil modellerinin doğruluk-verimlilik dengesi analizi yapmıştır. Şu an itibarıyla **Google henüz Gemma 4 için resmi bir teknik rapor yayınlamamıştır**.

---

## Tüm Platformlarda Yayın Zaman Çizelgesi: Benzeri Görülmemiş İlk Gün Ekosistem Kapsamı

Gemma 4'ün yayın stratejisi açık kaynak model tarihinde eşi görülmemiş niteliktedir -- **neredeyse tüm büyük yapay zeka araçları ve platformları 2 Nisan'da aynı gün destek sağladı**; bu da Google'ın yayın öncesinde ekosistem ortaklarıyla derin bir koordinasyon yürüttüğünü göstermektedir.

**2 Nisan'da ilk gün kullanıma sunulan platformlar ve araçlar:**

- **Hugging Face**: `google/gemma-4-*` ad alanı altında tüm varyantlar yüklendi; 10 Nisan itibarıyla 31B model 1,33 milyon+, 26B ise 1,05 milyon+ indirmeye ulaştı; topluluk tarafından gemma4 etiketiyle 1.156+ model oluşturuldu
- **Google AI Studio / Gemini API**: 31B ve 26B MoE aynı gün deney ve API çağrıları için kullanılabilir durumda
- **Vertex AI**: Kendi barındırma uç noktaları ve ince ayar desteği; Cloud Run üzerinde NVIDIA RTX PRO 6000 GPU ile dağıtım imkanı
- **Kaggle**: Model ağırlıkları aynı gün indirilebilir; eş zamanlı olarak "Gemma 4 Good Challenge" başlatıldı
- **Ollama**: `gemma4` adıyla 17 model etiketi sunuldu; 10 Nisan itibarıyla indirme sayısı **1,8 milyon+**
- **LM Studio**: Özel model sayfası lmstudio.ai/models/gemma-4, dört varyantın tamamı mevcut
- **NVIDIA NIM/NeMo**: Ücretsiz prototipleme + NeMo Automodel ince ayar desteği + NVFP4 niceleme kontrol noktaları
- **llama.cpp, vLLM, MLX, SGLang, Unsloth, Baseten, Keras, Docker**: Tamamı ilk gün desteği

**2-3 Nisan'da takip eden üçüncü taraf API sağlayıcıları:** OpenRouter (31B fiyatlandırması: girdi $0,14/M, çıktı $0,40/M token), Together AI, Fireworks AI, Replicate ve Hugging Face çıkarım sağlayıcıları aracılığıyla erişilen Featherless AI, Scaleway, OVHcloud ve diğerleri.

**10 Nisan itibarıyla hala Gemma 4 desteği sunmayan önemli platformlar:** **Groq** (3 Nisan'da topluluk tarafından özellik talebi gönderildi ancak henüz uygulanmadı), **AWS Bedrock** (yalnızca Gemma 3 listelenmiş; Gemma 4 için SageMaker üzerinden kendi barındırma dağıtımı gerekli), **Azure AI Foundry** (yine yalnızca Gemma 3 destekli; manuel dağıtım gerekli).

---

## Topluluk Coşkusu ve Çok Platformlu Tartışma Panoraması

Gemma 4'ün sosyal medya ilgisi net bir **"sızıntı ısınması -> yayın patlaması -> derinlemesine değerlendirme"** üç aşamalı eğrisi gösterdi.

**Birinci Aşama: Isınma Dönemi (28 Mart - 1 Nisan).** "significant-otter"ın LMSYS Arena'daki sızıntısı önce r/LocalLLaMA'da tartışma başlattı, ardından X/Twitter ve yapay zeka haber bültenlerine yayıldı. Demis Hassabis'in dört elmas emojisi ve Logan Kilpatrick'in tek kelimelik gönderisi beklentiyi daha da alevlendirdi.

**İkinci Aşama: Patlama Dönemi (2-4 Nisan).** Yayın günü, Hacker News'teki ana gönderi *"Google releases Gemma 4 open models"* **1306+ oy** aldı ve birçok kez ana sayfaya çıktı. AINews'un takip ettiği 12 alt bölüm ve 544 Twitter hesabının etkinlik puanı **3.412**'ye ulaştı. 48 saat içinde Ollama indirme sayısı 207.000'i aştı. llama.cpp'nin yaratıcısı **Georgi Gerganov (@ggerganov)** tarafından paylaşılan Gemma 4 26B A4B Q8_0'ın M2 Ultra'da gerçek zamanlı video işlemede **300 t/s**'ye ulaştığını gösteren demo, en viral teknik gösteri oldu.

**Üçüncü Aşama: Derinlemesine Değerlendirme Dönemi (4-10 Nisan).** Topluluk gerçek dağıtım ve karşılaştırmalı test aşamasına geçti. r/LocalLLaMA'da "Gemma 4 for 16 GB VRAM" niceleme parametre önerileri, TurboQuant KV cache niceleme deneyleri, Apple Silicon'da çoklu modalite ince ayar araçları (HN'de 152 oy) gibi çok sayıda uygulama paylaşımı ortaya çıktı. M3 Pro üzerinde Gemma E2B ile gerçek zamanlı ses-video yapay zekası gerçekleştiren bir demo hem Reddit'te hem HN'de ilgi uyandırdı.

**Çin topluluğu tarafında**, Zhihu'da Gemma 4 hakkında birçok yüksek etkileşimli gönderi derinlemesine tartışıldı. Xinzhiyuan *"31B, 20 kat büyük devleri ezdi"* başlığıyla haberleştirdi. "Büyük dil modeli konusunda seçkin yanıtlayıcı" unvanlı bir kullanıcının test sonuçları şöyleydi: 31B kalitesi DeepSeek V3.2 ile eşdeğer, aynı çıktı kalitesine Qwen3.5-27B'nin yalnızca **%65 token**'ıyla ulaşıyor, ancak **muhakeme tutarlılığı Qwen3.5'ten belirgin şekilde düşük** (tüm test sorularından yalnızca 1 tanesi 3 çıktıda tutarlı kalırken, Qwen3.5'te bu sayı 8). Ayrıca **Gemma 4'ün yayınlanmasından 90 dakika sonra Heretic v1.2.0 ile jailbreak edilmesi** (KL divergence yalnızca 0,1522, yetenek kaybı neredeyse sıfır) olayı, Zhihu'da yapay zeka güvenliğinin temel sınırlamaları hakkında geniş bir tartışma başlattı.

---

## Övgü ve Eleştiri: Topluluk Değerlendirmesinin İki Yüzü

**Topluluğun yüksek düzeyde takdir ettiği beş husus:** Apache 2.0 lisansı genel olarak "en önemli tek değişiklik" olarak görüldü ve Gemma 1-3'ü rahatsız eden kurumsal hukuki sürtünmeleri ortadan kaldırdı. **Parametre verimliliği** son derece etkileyici -- 31B, 200B+ modellerle rekabet ediyor; 26B MoE yalnızca 3,8B aktif parametreyle 31B kalitesine yaklaşıyor ve "mevcut en iyi zeka/parametre oranı" olarak nitelendiriliyor. Uç cihaz dağıtım yeteneği, E2B'nin 2 GB bellekte çalışmasını mümkün kılıyor; "VRAM yetersizliği çeken kullanıcıların ilk kez yerel olarak günlük kullanıma uygun bir model çalıştırabildiği an" olarak tanımlandı. İlk gün ekosistem kapsamının genişliği daha önce görülmemiş düzeydeydi. Gemma 3'e kıyasla performans artışı topluluk tarafından "bu artımlı bir iyileştirme değil, tamamen farklı bir model" olarak değerlendirildi.

**Başlıca eleştiriler şu noktalara odaklandı:** MoE çıkarım hızı beklentilerin altında -- 26B A4B, RTX 5060 Ti'de yalnızca yaklaşık 11 t/s elde ederken Qwen 3.5 35B-A3B 60+ t/s'ye ulaşabiliyor; MoE yönlendirme ek yükü belirgin. **Yayın başlangıcında ince ayar araç zincirinde sorunlar yaşandı** -- PEFT, Gemma4ClippableLinear katmanlarını işleyemedi, düz metin verileri mm_token_type_ids gerektirdi vb. Topluluk, söylentilerdeki daha büyük 120B MoE modelinin henüz yayınlanmamış olmasından hayal kırıklığı duydu. Ses modalitesinin yalnızca küçük modellerle (E2B/E4B) sınırlı kalıp 26B/31B'de bulunmaması bir eksiklik olarak görüldü. Muhakeme tutarlılığı ve halüsinasyon sorunları -- bir botanik benchmark testinde arama artırımlı mod etkin olmasına rağmen yalnızca 2,5/5 puan elde edildi. Redis'in yaratıcısı **antirez**'in HN'deki eleştirisi geniş tartışma başlattı: *"ELO puanlarını ana benchmark metriği olarak göstermek son derece yanıltıcı. Büyük Dense Gemma 4 modeli, çoğu benchmark'ta Qwen 3.5 27B Dense'i geçmiyor gibi görünüyor."*

**Başlıca rakiplerle karşılaştırma üzerindeki konsensüs:** **Qwen 3.5** ile karşılaştırma en çok tartışılan konu oldu -- benchmark'larda ikisi birbirine yakın; Qwen 3.5, MMLU Pro'da (%86,1 vs %85,2) ve GPQA Diamond'da küçük bir farkla önde, Gemma 4 ise AIME ve Codeforces'ta önde; ancak Qwen çıkarım hızında daha hızlı ve Agent görevlerinde daha güvenilir. Bir HN yorumcusu bunu şöyle özetledi: "Gemma 4 daha iyi hissettiriyor, Qwen 3.5 daha iyi kullanılıyor." **Llama 4** ile karşılaştırıldığında Gemma 4, lisans açıklığı (Apache 2.0 vs Llama'nın 700M MAU kısıtlaması) ve dağıtım esnekliğinde (telefondan iş istasyonuna vs Llama yalnızca sunucu düzeyinde) belirgin avantajlara sahip. **DeepSeek V3.2** ile karşılaştırıldığında, Zhihu test kullanıcıları Gemma 4 31B kalitesinin "eşdeğer" olduğunu ancak parametre maliyetinin daha düşük olduğunu değerlendirdi. Dikkat çekici bir husus olarak, **31B model, rakiplerinden çok daha az toplam parametre ile Kimi K2.5 (744B-A40B) ve GLM-5 (1T-A32B) ile birlikte küresel düzeyde en üst sıra açık modeller arasında yer aldı**.

---

## Sonuç: Gemma 4, Açık Modellerin Rekabet Ortamını Yeniden Tanımlıyor

Gemma 4 yalnızca bir teknik yükseltme değil, aynı zamanda Google'ın açık kaynak yapay zeka stratejisinde köklü bir yön değişikliğidir. Kısıtlayıcı lisanstan Apache 2.0'a, yalnızca metinden dört modaliteye, tek Dense mimariden Dense+MoE çift hat ilerlemesine -- bu değişikliklerin bileşik etkisi Gemma 4'ü 2026'nın bugüne kadarki en çok dikkat çeken açık model yayını haline getirdi. **Gerçek yenilik herhangi tek bir mimari teknikte değil, PLE, paylaşımlı KV cache, p-RoPE, 128 küçük uzman MoE gibi bilinen tekniklerin ustaca birleşiminde yatıyor**; Zhihu'daki bir teknik analistin ifadesiyle: "Her teknik tek başına yeni değil, ama kombinasyonları gerçekten güçlü." Sebastian Raschka'nın analizi de bunu doğruluyor -- 31B'nin mimarisi Gemma 3'ten neredeyse hiç değişmemiş; performans sıçraması ağırlıklı olarak eğitim tarifi ve verilerdeki iyileştirmelerden kaynaklanıyor.

Geleceğe bakıldığında, topluluk hala üç şeyi bekliyor: söylentilerdeki daha büyük 120B+ MoE modelinin yayınlanıp yayınlanmayacağı, ince ayar araç zinciri kararlılığının ne zaman iyileşeceği ve AWS Bedrock ile Azure gibi büyük bulut platformlarının doğal entegrasyonunun ne zaman geleceği. Nathan Lambert'in değerlendirmesi muhtemelen en isabetli olanı: *"Gemma 4'ün başarısı tamamen kullanım kolaylığına bağlı... benchmark puanlarına değil."* Yayından henüz bir hafta geçmiş olup ekosistem hala olgunlaşma sürecinde, ancak yön zaten netleşmiş durumda -- Google nihayet açık model alanında kendi ritmini buldu.
