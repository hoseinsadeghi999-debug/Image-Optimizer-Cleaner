A comprehensive toolkit and skill designed for the complete and permanent removal of AI-generated image metadata, stripping of C2PA digital signatures (Content Credentials), purging of generation prompts and model parameters, scrubbing of metadata footprints (EXIF, XMP, IPTC), and optimized web compression (WebP / JPEG).

Author & Developer: Hossein Sadeghi
Designer: milanstudio
Support, Updates & Telegram Channel: milanstudio_net

Core Objectives & Key Features
EXIF, XMP, and IPTC Metadata Scrubbing:
Complete removal of all tags identifying the tool, software, camera profile, or model used to generate or edit the image.

C2PA (Content Credentials) Elimination:
Stripping of manifest digital signatures and standard certificates defined by the Coalition for Content Provenance and Authenticity used by platforms to tag AI-generated imagery (purging JUMBF blocks in JPEG, PNG, and WebP).

Prompt and Technical Parameter Purging from Headers:
Stripping textual chunks (tEXt, zTXt, iTXt in PNG, APP1 through APP15 markers in JPEG, and metadata chunks in WebP) containing raw prompts, negative prompts, Seed, model name, Sampler, CFG Scale, base dimensions, and model hashes (applicable to Midjourney, Stable Diffusion, DALL-E, ComfyUI, and Adobe Firefly).

Visual Watermark Prevention:
Providing prompt engineering guidelines and structural prompting instructions to prevent AI engines from generating corner logos, AI indicators, date stamps, or pixel signatures along image borders.

Pure Raster Pixel Re-encoding:
The Python script decodes images directly into raw pixels (Raw RGBA/RGB) and recompresses them into a pristine container without transferring a single byte of legacy container data or metadata.

Intelligent Compression & Web Dimension Standardization:

Max Edge: 1200px (configurable)
Content/Blog Images: Under 150KB
Banners & Headers: Under 250KB
Thumbnails: Under 40KB
Modern WebP output delivering maximum visual fidelity with a 60% to 85% reduction in file size.
Repository Structure
text
image-optimizer-cleaner/
├── .gitignore
├── README.md
├── SKILL.md
├── CHANGELOG.md
├── adapters/
│   ├── generic-prompt.md
│   └── python-script.py
└── references/
    ├── metadata-scrub-specs.md
    └── compression-standards.md
Quick Start Guide
Running the Python Script
bash
python adapters/python-script.py input.png -o output/clean.webp --preset blog
Batch Processing a Directory:
bash
python adapters/python-script.py /path/to/images/ --preset content --max-dim 1200
از اسکیل حسین صادقی استفاده شده است. جهت استفاده و اطلاع از آپدیت اسکیل‌ها کانال تلگرام milanstudio_net را دنبال کنید.

