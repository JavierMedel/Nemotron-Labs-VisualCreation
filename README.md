<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/nvidia-logo-dark.png">
    <img src="./assets/nvidia-logo-light.png" width="176" alt="NVIDIA">
  </picture>
  <br>
  <sub>Independent reading guide</sub>
</p>

<h1 align="center">Nemotron-Labs-VisualCreation</h1>

<p align="center"><strong>Pixel as Code for Agentic Visual Creation</strong></p>
<p align="center">From generated images to editable webpages, charts, and slides.</p>

<p align="center">
  <strong><a href="https://arxiv.org/pdf/2611.31358">Read the paper (PDF)</a></strong>
  &nbsp;·&nbsp;
  <strong><a href="https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B">NVIDIA model card</a></strong>
</p>

<p align="center">
  <a href="./NVIDIA-Labs-Image-Figure1.png"><img src="./NVIDIA-Labs-Image-Figure1.png" width="680" alt="Raster image showcase with a chocolate-making infographic, a Tokyo travel journal, portraits, moss lettering, and product photography."></a>
</p>
<p align="center"><sub>NVIDIA’s raster showcase · <a href="https://arxiv.org/pdf/2611.31358#page=2">Figure 2</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub></p>

## How Pixel as Code works

**Generate a representation → Render it → Inspect the result**

- **Raster images.** Nemotron-Labs-Image-30B-A3B predicts discrete visual tokens. The image tokenizer decodes them into pixels, and a vision-language judge selects the best rendered candidate.
- **Editable artifacts.** Outputs such as SVG, webpages, and charts retain their source structure. For browser-based artifacts, the system checks the render for issues such as clipped text or overlapping elements and keeps a repair when it improves the result.
- **Hybrid designs.** A generated image can sit inside a webpage whose layout, text, and interactions remain editable.

## Results reported in the paper

| Evaluation | Result | Context |
| --- | --- | --- |
| Tokenizer reconstruction | 26.08 → **29.57 dB** PSNR | About 178,000 images |
| Tokenizer speedup | **7.13×** encode · **10.93×** decode | A100, batch size 1 |
| GenEval2 | 31.71 → **52.56** | Soft-TIFA GM |
| WISE Verified | 46.30 → **88.60** | Visual knowledge |
| VisionCode vs. Kimi K3.1 Pro | **98.27** vs. 94.44 | Five-task aggregate |

The tokenizer numbers use Emu3.5 IBQ as the baseline. For both GenEval2 and WISE Verified, the standalone and Nemotron agentic runs use the same image generator.

The standalone coding comparison uses VisionCode-120B-A12B. The aggregate gives equal weight to chart reconstruction, image-to-SVG, text-to-SVG, webpage reconstruction, and document structure extraction.

## Start reading

- **See what stays editable.** Figure 4 shows generated webpages, vector icons, slides, and charts. [Structured showcase](https://arxiv.org/pdf/2611.31358#page=4)
- **Follow a request through the system.** Figure 5 shows how the agent selects raster candidates and repairs browser-based designs. [Workflow diagram](https://arxiv.org/pdf/2611.31358#page=6)
- **Go beyond the headline scores.** Section 6 breaks down what each benchmark measures. [Experiments](https://arxiv.org/html/2611.31358v1#S6)

---

Research by Guo Chen and colleagues. [Paper and full author list on arXiv](https://arxiv.org/abs/2611.31358) · [NVIDIA logo source](https://nvidianews.nvidia.com/multimedia/corporate/nvidia-logos)
