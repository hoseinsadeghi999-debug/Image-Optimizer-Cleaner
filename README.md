# Image Optimizer & Cleaner

A comprehensive toolkit and skill designed for the complete and permanent removal of AI-generated image metadata, stripping of C2PA digital signatures (Content Credentials), purging of generation prompts and model parameters, scrubbing of metadata footprints (EXIF, XMP, IPTC), and optimized web compression (WebP / JPEG).

---

## About the Author, Credits & Contact

This skill and repository were designed and developed by **Hossein Sadeghi**, Senior SEO Consultant and Founder of [Milan Studio](https://milanstudio.net).

- **Website:** [milanstudio.net](https://milanstudio.net)
- **Get More Skills:** Join the Telegram channel [@milanstudio_net](https://t.me/milanstudio_net) for more specialized AI workflows, SEO tools, and expert skills.
- **SEO Consulting & Inquiries:** For SEO consultation, technical questions, or project collaborations, reach out directly on Telegram at [@hosseinsadeghi999](https://t.me/hosseinsadeghi999).

---

## Core Objectives & Key Features

- **EXIF, XMP, and IPTC Metadata Scrubbing:** Complete removal of all tags identifying the tool, software, camera profile, or model used to generate or edit the image.
- **C2PA (Content Credentials) Elimination:** Stripping of manifest digital signatures and standard certificates defined by the Coalition for Content Provenance and Authenticity used by platforms to tag AI-generated imagery (purging JUMBF blocks in JPEG, PNG, and WebP).
- **Prompt and Technical Parameter Purging:** Stripping textual chunks (`tEXt`, `zTXt`, `iTXt` in PNG, `APP1` through `APP15` markers in JPEG, and metadata chunks in WebP) containing raw prompts, negative prompts, Seed, model names, Sampler settings, CFG Scale, base dimensions, and model hashes (applicable to Midjourney, Stable Diffusion, DALL-E, ComfyUI, and Adobe Firefly).
- **Visual Watermark Prevention:** Providing prompt engineering guidelines and structural prompting instructions to prevent AI engines from generating corner logos, AI indicators, date stamps, or pixel signatures along image borders.
- **Pure Raster Pixel Re-encoding:** Decoding images directly into raw pixels (Raw RGBA/RGB) and recompressing them into a pristine container without transferring a single byte of legacy container data or metadata.
- **Intelligent Compression & Web Dimension Standardization:**
  - **Max Edge:** 1200px (configurable)
  - **Content/Blog Images:** Under 150KB
  - **Banners & Headers:** Under 250KB
  - **Thumbnails:** Under 40KB
  - Modern WebP output delivering maximum visual fidelity with a 60% to 85% reduction in file size.

---

## Repository Structure

```text
Image-Optimizer-Cleaner/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── .gitignore
├── adapters/
│   ├── README.md
│   ├── generic-prompt.md
│   └── python-script.py
├── examples/
│   ├── sample-before.png
│   └── sample-after.webp
└── references/
    ├── metadata-scrub-specs.md
    └── compression-standards.md
```

---

## Checking for Updates

The canonical repository for this project is hosted at:

`https://github.com/hoseinsadeghi999-debug/Image-Optimizer-Cleaner`

You can verify the latest release or compare changes in `CHANGELOG.md` against your local copy. When connected to the internet or running within automated CI/CD workflows, check this repository periodically for updated metadata specifications and newer compression presets.

---

## Installation & Usage

### 1. Running the Python Script
Run the script to process individual images or directories:

```bash
# Single image optimization:
python adapters/python-script.py input.png -o output/clean.webp --preset blog

# Batch processing an entire folder:
python adapters/python-script.py /path/to/images/ --preset content --max-dim 1200
```

### 2. Platform & Skill Setup
- **Native Skill Loaders:** If your AI assistant or agent platform supports custom skills, load `SKILL.md` directly.
- **Generic Setup:** For tools without native skill loaders, copy the instructions from `adapters/generic-prompt.md` into your custom instructions or prompt chain.

### Recommended Dimension & Weight Benchmarks
| Asset Type | Target Dimension (Max Edge) | Target File Weight | Recommended Format |
| :--- | :--- | :--- | :--- |
| **Blog & Article Inline** | 1200px | < 150 KB | WebP (Lossy 82-85) |
| **Hero / Header Banners** | 1600px - 1920px | < 250 KB | WebP (Lossy 80-85) |
| **Thumbnails & Cards** | 400px - 600px | < 40 KB | WebP (Lossy 80) |
| **Transparent UI Assets** | 800px | < 100 KB | WebP (Lossless / High Effort) |

---

## Limitations & Standards

- This tool strips technical metadata, digital footprints, and embedded prompts, ensuring clean assets for web publishing and SEO performance.
- It does not modify intentional artistic elements within the image raster itself unless downscaling or format conversion is specified.
- Compression presets are calibrated to maintain crisp visual fidelity while strictly adhering to modern Core Web Vitals performance benchmarks.

---

## Frequently Asked Questions (FAQ)

**Does this script remove C2PA / Content Credentials completely?**  
Yes. By decoding the image into raw raster pixel matrices and writing them into a freshly generated container, all C2PA manifest blocks (such as JUMBF metadata structures) are completely discarded.

**Will this degrade image quality?**  
No noticeable quality degradation occurs. The presets balance visual fidelity and compression algorithms (WebP / MozJPEG standard) to maintain professional visual standards for web and SEO use.

**Does this bypass search engine AI detection?**  
While this tool purges all embedded metadata, prompts, and provenance credentials, it focuses on standard web hygiene, privacy, and Core Web Vitals optimization. True SEO performance relies on relevance, user value, and search intent alignment.

**Where can I find more skills or get SEO consultation?**  
- For more skills and workflows: Join [@milanstudio_net](https://t.me/milanstudio_net).  
- For professional SEO consulting or direct inquiries: Contact Hossein Sadeghi via Telegram at [@hosseinsadeghi999](https://t.me/hosseinsadeghi999) or visit [Milan Studio](https://milanstudio.net).
