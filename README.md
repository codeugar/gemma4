# Gemma 4 — Free Online Multimodal AI Platform

**[Try Gemma 4 Free →](https://gemma4.run)**

Gemma 4 is Google's most capable open-source AI model family. **[Gemma4 Tools](https://gemma4.run)** provides free online access to Gemma 4 models — no signup, no API key, no cost. Chat with text, upload images, and process audio — all in one platform.

> Community project, not affiliated with Google. Powered by Google's Gemini API free tier.

---

## What is Gemma 4?

Gemma 4 is a family of open-source multimodal AI models released by Google, distilled from the Gemini 3 architecture. Unlike the closed-source Gemini API, Gemma 4 models are fully open — you can deploy them locally or use them free online through **[Gemma4 Tools](https://gemma4.run)**.

Gemma 4 supports **text, image, and audio** understanding with up to **256K context window**, making it one of the most versatile open-source AI models available today.

## Gemma 4 Model Family

| Model | Parameters | Modalities | Best For | VRAM |
|-------|-----------|------------|----------|------|
| **Gemma 4 E2B** | 2B | Text + Image | Mobile & embedded devices | ~1.5 GB |
| **Gemma 4 E4B** | 4B | Text + Image | Laptops & edge deployment | ~2.8 GB |
| **Gemma 4 27B MoE** | 27B (MoE) | Text + Image + Audio | Servers, everyday chat | ~15 GB |
| **Gemma 4 31B** | 31B (Dense) | Text + Image + Audio | Complex reasoning (recommended) | ~18 GB |

### 27B MoE vs 31B Dense — Which to Choose?

- **Gemma 4 27B MoE**: Faster inference with ~4B active parameters. Ideal for everyday chat and general tasks.
- **Gemma 4 31B Dense**: Higher quality output for complex reasoning, analysis, and demanding workloads.

## Gemma 4 Multimodal Capabilities

### Text Understanding

Fluent conversation, long-document analysis, and code generation — powered by Gemma 4's 256K context window. Handle entire codebases, research papers, and lengthy documents in a single prompt.

### Image Understanding

Upload any image to Gemma 4 for instant descriptions, visual Q&A, and multi-image comparison. From diagrams to photographs, Gemma 4 provides detailed visual analysis.

### Audio Understanding

Native audio input for speech-to-text, meeting summaries, and content extraction. Gemma 4's audio capabilities eliminate the need for separate transcription tools.

## Gemma 4 vs Qwen 3.5

| Dimension | Gemma 4 | Qwen 3.5 |
|-----------|---------|----------|
| **Thinking Efficiency** | ✅ Token-efficient reasoning | ⚠️ Tends to overthink |
| **Coding** | ⚠️ Capable | ✅ Stronger |
| **Multimodal** | ✅ Text + Image + Audio | ❌ Not supported |
| **European Languages** | ✅ Strong | ⚠️ Average |
| **Chinese** | ⚠️ Average | ✅ Strong |
| **Long Context** | ✅ 256K tokens | ⚠️ 128K tokens |
| **Tool Ecosystem** | ⚠️ Growing | ✅ Mature |
| **License** | ✅ Apache 2.0 | ✅ Apache 2.0 |

Gemma 4's key advantages: **native multimodal support**, **256K context window**, and **superior thinking efficiency** — generating better results with fewer tokens.

## Online Tools

**[Gemma4 Tools](https://gemma4.run)** offers free access to Gemma 4 capabilities:

| Tool | Status | Description |
|------|--------|-------------|
| **Multimodal Chat** | ✅ Available | Chat with Gemma 4 — upload images and audio |
| **Image Describer** | ✅ Available | Upload an image, get a detailed Gemma 4 description |
| **Code Assistant** | ✅ Available | Describe your needs, Gemma 4 writes the code |
| **Document Q&A** | 🔜 Coming Soon | Ask questions about your documents |
| **Translation Assistant** | 🔜 Coming Soon | Translate across 140+ languages with Gemma 4 |
| **Audio Summarizer** | 🔜 Coming Soon | Summarize audio and meeting recordings |

**[→ Try all tools free at gemma4.run](https://gemma4.run)**

## Run Gemma 4 Locally

Deploy Gemma 4 on your own hardware with Ollama:

```bash
# Install Ollama (macOS/Linux)
curl -fsSL https://ollama.com/install.sh | sh

# Run Gemma 4 27B (quantized)
ollama run gemma4:27b-it-q4_K_M

# Or run Gemma 4 smaller variants
ollama run gemma4:4b
ollama run gemma4:2b
```

For manual setup, download GGUF-format Gemma 4 models from [HuggingFace](https://huggingface.co/collections/google/gemma-4-686b48a0be049dd0bd8a6497).

### Local VRAM Requirements

| Gemma 4 Model | VRAM Required |
|---------------|--------------|
| Gemma 4 E2B | ~1.5 GB |
| Gemma 4 E4B | ~2.8 GB |
| Gemma 4 27B MoE | ~15 GB |
| Gemma 4 31B Dense | ~18 GB |

## FAQ

### What is the relationship between Gemma 4 and Gemini?

Gemma 4 is distilled from the Gemini 3 architecture and released by Google as open-source under Apache 2.0 license. While Gemini is a closed-source API, Gemma 4 can be deployed locally or used free online through [Gemma4 Tools](https://gemma4.run).

### Is Gemma4 Tools free?

Yes, completely free. Powered by Google's Gemini API free tier — no signup required. Visit [gemma4.run](https://gemma4.run) to start using Gemma 4 instantly.

### Is my data safe?

All data is processed through Google's official API. Gemma4 Tools does not store your uploads or conversation history.

### Does Gemma 4 support Chinese?

Yes, Gemma 4 supports over 140 languages including Chinese. For Chinese-heavy workloads, we recommend testing both Gemma 4 and Qwen series to find the best fit.

### How many languages does Gemma 4 support?

Gemma 4 supports 140+ languages, with particularly strong performance in English and European languages. It handles multilingual tasks including translation, summarization, and conversation across all supported languages.

## Gemma 4 Timeline: From Leak to Phenomenon

<p align="center">
  <img src="assets/gemma-timeline.png" alt="Gemma Model Family Evolution Timeline" width="800">
</p>

A comprehensive deep dive into Gemma 4 — covering the full Gemma series evolution, the "significant-otter" leak, architecture innovations, benchmark breakthroughs, day-one ecosystem coverage, and community reception.

**[Read the full timeline →](TIMELINE.md)**

Available in 12 languages: [English](TIMELINE.md) | [Español](TIMELINE.es.md) | [Português](TIMELINE.pt.md) | [日本語](TIMELINE.ja.md) | [한국어](TIMELINE.ko.md) | [Deutsch](TIMELINE.de.md) | [Français](TIMELINE.fr.md) | [Türkçe](TIMELINE.tr.md) | [繁體中文](TIMELINE.zh-TW.md) | [简体中文](TIMELINE.zh-CN.md) | [Русский](TIMELINE.ru.md) | [العربية](TIMELINE.ar.md)

## Links

- **[Gemma4 Tools — Free Online Platform](https://gemma4.run)** — Use Gemma 4 models free, no signup
- [Google Gemma 4 Official Page](https://ai.google.dev/gemma)
- [Gemma 4 on HuggingFace](https://huggingface.co/collections/google/gemma-4-686b48a0be049dd0bd8a6497)
- [Ollama — Run Gemma 4 Locally](https://ollama.com)

---

<p align="center">
  <b><a href="https://gemma4.run">🌐 gemma4.run</a></b> — Free Gemma 4 AI Tools Online<br>
  Text · Image · Audio | Google's Most Capable Open Model
</p>
