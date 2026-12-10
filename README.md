# Advances in Quantization for Large Language Models and Vision-Language Models (2023 to 2025)

## What this is

A white paper by **Aditya Saxena**, written in collaboration with UC Irvine Computer Science faculty, April to June 2025.

- **Read online:** https://asaxena9.github.io/llm-quantization-whitepaper/
- **PDF:** [Aditya_Saxena_LLM_Quantization_Whitepaper_2025.pdf](docs/Aditya_Saxena_LLM_Quantization_Whitepaper_2025.pdf) (12 pages, US Letter)
- **Source text:** [paper/whitepaper.md](paper/whitepaper.md)

The repository holds the paper's Markdown source and the two scripts that turn it into the web page and the PDF. Both generated files are tracked, so the published versions are always in the repository.

## State

Finished and published. The web version is served by GitHub Pages from `docs/` on `main`. Nobody else builds on this repository, and no further edits are planned. Changes are made only to fix an error in the paper; edit `paper/whitepaper.md` and rebuild both versions (see "Rebuilding the web and PDF versions" below).

## Check

```bash
python3 tools/build_site.py && git diff --exit-code docs/index.html && echo PASS
```

Expected: `wrote .../docs/index.html (50,172 bytes); sections: 8; references: 10`, then `PASS`. It rebuilds the web page from the Markdown source and confirms it is byte-identical to the published one. It needs pandoc on PATH (identical output was measured with pandoc 3.6.2; another pandoc version may change the HTML slightly without the paper being wrong). The PDF build (`tools/build_pdf.py`) is not part of the check: it needs Google Chrome and overwrites the published PDF, so run it only when the paper changes.

## Data and models

None. Everything is in git: the source text (`paper/`), the web page and the PDF (`docs/`, the PDF is 0.6 MB) and the two build scripts (`tools/`). Nothing is kept outside the repository.

## Neighbours and notes

Nothing else depends on this repository and it depends on nothing. It shares a theme with the author's other work on small quantized language models for devices, but no code or data. There are no separate notes; the paper and this README are the whole record.

## Abstract

Large language models and vision-language models are too large to serve cheaply, or to run on consumer and edge hardware, at full precision. This white paper reviews the post-training quantization methods published between 2023 and 2025 that made 4-bit weights, and 8-bit or even 4-bit activations, practical without full retraining: GPTQ, AWQ, OWQ, SpQR, SqueezeLLM, SmoothQuant and Atom, plus the first results on vision-language models. For each method it explains the core idea, the reported accuracy cost, and the memory and speed gains, and it closes with where quantization is used in edge and cloud deployment and what remains open, including quantization-aware training for large models.

## What the paper covers

1. Why quantization matters for LLMs and VLMs (memory, bandwidth and cost) and the trade-off between post-training quantization and quantization-aware training.
2. Post-training weight-only methods: GPTQ, AWQ, OWQ, SpQR and SqueezeLLM.
3. Quantizing weights and activations together: LLM.int8(), SmoothQuant and Atom, and why activation outliers are the hard part.
4. Quantization for vision-language models, including AWQ on multi-modal models and on-device VLM inference.
5. A side-by-side comparison of seven methods: precision, accuracy impact and notable results.
6. Real-world use in edge and cloud deployment, and the open problem of quantization-aware training for large models.

## Key findings, as reported by the cited papers

- **4-bit weights are close to lossless for 7B to 70B models.** GPTQ reports about 3.25 times faster inference than FP16 on an A100. AWQ with its TinyChat engine reports more than 3 times faster generation and runs a 70B Llama-2 on a 64 GB Jetson Orin.
- **Handling outlier weights buys the last bits.** OWQ's 3.1-bit models match 4-bit GPTQ. SpQR stays within 1% perplexity of the full model with more than 4 times less memory and about 15% faster inference. SqueezeLLM's 3-bit models run 2.3 times faster than FP16 on an A6000.
- **Quantizing activations needs outlier smoothing.** SmoothQuant's W8A8 gives a 1.56 times speedup and 2 times less memory with negligible accuracy loss. Atom's W4A4 reports up to 7.7 times higher throughput with a slight accuracy loss.
- **The same methods carry over to vision-language models.** AWQ was the first method shown to work on multi-modal LLMs without degradation, which makes captioning and visual question answering possible on edge devices.
- **Quantization-aware training is the main open direction.** Brief fine-tuning recovers most of the loss at 8 bits, while 4-bit QAT remains costly and hard.

## Methods compared

| Method | Venue | Precision | Headline result |
|---|---|---|---|
| GPTQ | ICLR 2023 | 3 to 4 bit weights | 175B model on a single GPU with near-original accuracy; more than 3 times faster than FP16 on an A100 |
| AWQ | MLSys 2024 | 4 bit weights | Better perplexity than GPTQ from 7B to 70B; first method shown to work on multi-modal LLMs |
| OWQ | AAAI 2024 | about 3.1 bit, mixed | 3.1-bit accuracy equal to 4-bit GPTQ; weak column tuning for cheap task adaptation |
| SpQR | arXiv 2023 | 3 to 4 bit weights plus sparse outliers | Under 1% perplexity loss; 33B model on a single 24 GB GPU |
| SqueezeLLM | ICML 2024 | 3 bit average | Perplexity gap to FP16 cut by up to 2.1 times; 2.3 times faster on an A6000 |
| SmoothQuant | ICML 2023 | 8 bit weights and activations | INT8 for all layers via activation smoothing; 1.56 times faster, 2 times less memory |
| Atom | MLSys 2024 | 4 bit weights and activations | Near-FP16 accuracy at 4 bits; up to 7.7 times higher serving throughput |

## Repository layout

| Path | What it is |
|---|---|
| `paper/whitepaper.md` | The paper in Markdown, the source of truth for both other formats |
| `docs/index.html` | The web version, generated by `tools/build_site.py` and served by GitHub Pages |
| `docs/Aditya_Saxena_LLM_Quantization_Whitepaper_2025.pdf` | The PDF, generated by `tools/build_pdf.py` |
| `tools/` | The two build scripts (they need pandoc, Google Chrome and the pypdf package) |

## Rebuilding the web and PDF versions

```bash
python3 tools/build_site.py
python3 tools/build_pdf.py
```

## Citing this paper

```bibtex
@misc{saxena2025quantization,
  author       = {Saxena, Aditya},
  title        = {Advances in Quantization for Large Language Models and Vision-Language Models (2023 to 2025)},
  year         = {2025},
  month        = jun,
  howpublished = {White paper, written in collaboration with UC Irvine Computer Science faculty},
  url          = {https://github.com/asaxena9/llm-quantization-whitepaper}
}
```

## License

No license has been applied yet, so all rights are reserved. Contact the author about reuse.
