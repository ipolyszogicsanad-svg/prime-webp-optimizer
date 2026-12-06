# PRIME WebP Optimizer

**Free, open-source bulk image resizing and WebP optimization for e-commerce, photographers and content creators.**

[Launch the optimizer](https://ipolyszogicsanad-svg.github.io/prime-webp-optimizer/) · [Report an issue](https://github.com/ipolyszogicsanad-svg/prime-webp-optimizer/issues)

![License](https://img.shields.io/badge/license-MIT-blue) ![Version](https://img.shields.io/badge/version-1.0.1-gold)

## Why this project exists

Preparing images for online stores often means resizing and converting many files individually, while meeting strict file-size requirements. PRIME WebP Optimizer aims to simplify this repetitive workflow with a free, browser-based tool that requires no account or installation.

The project originated from practical e-commerce image preparation needs. Its goal is to make the same workflow accessible to other store owners and creators.

## Features

- Batch image resizing and WebP conversion.
- Custom output dimensions and maximum file size (decimal KB: 1 KB = 1,000 bytes).
- Automatic quality adjustment to meet the specified size limit whenever possible.
- Aspect-ratio preservation, optional upscaling, white or transparent canvas background.
- Presets: 1200 × 1200 / 100 KB, 1200 × 1200 / 160 KB, and 1200 × 675 / 120 KB.
- SEO-friendly filenames based on the input filename, with optional unique suffixes.
- Individual WebP downloads and batch ZIP export.
- Hungarian and English interfaces.
- Responsive layout and on-device image processing.
- Native Canvas WebP encoding with a WebAssembly fallback for browsers without native export support.

## Quick start

1. Open the [live application](https://ipolyszogicsanad-svg.github.io/prime-webp-optimizer/).
2. Select or drag and drop images.
3. Set the desired output dimensions and maximum file size.
4. Choose background, upscaling and filename options.
5. Click **Optimize** (Hungarian: **Optimalizálás**).
6. Download individual WebP files or the ZIP archive.

The tool fits images within the selected canvas without stretching or cropping. It does not remove existing image backgrounds. Output files can be larger than the original if they are resized or encoded at a higher quality; the requested maximum is still enforced. If the target cannot be reached at the requested dimensions, the file is reported as unsuccessful.

## Compatibility and limitations

Version 1.0.1 has been manually tested on an iPhone for JPEG-to-WebP conversion, individual download and ZIP download. This is an initial compatibility test, not a guarantee of support for every device or image format.

- JPEG, PNG, WebP, GIF, BMP and AVIF are accepted by the file picker; decoding depends on browser support.
- Animated inputs produce a still image.
- Output dimensions are limited to 1–4096 pixels per side. The size limit is 1–20,000 KB.
- Large batches may be limited by available device memory.
- The fallback encoder requires internet access unless its resources are already available to the browser.

## Privacy and implementation

Image processing runs locally using the browser's Canvas API. The application does not implement image uploads, server-side conversion or analytics. ZIP archives are generated locally.

When native WebP encoding is unavailable, the application dynamically loads the [jSquash WebP encoder](https://github.com/jamsinclair/jSquash) (version 1.5.0) via jsDelivr or esm.sh. This involves third-party network requests for code and WebAssembly resources; the intended image-processing flow does not send image files to those services. External code and hosting providers have their own security and privacy considerations.

The application currently consists of a single `index.html` file containing HTML, CSS and JavaScript. GitHub Pages provides static hosting.

## Local development

Clone the repository and serve its contents using a local HTTP server:

```sh
git clone https://github.com/ipolyszogicsanad-svg/prime-webp-optimizer.git
cd prime-webp-optimizer
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Internet access may be required for the fallback encoder.

## Roadmap

Planned, not yet implemented:

- Custom product-name prefixes and improved filename controls.
- Before/after image comparison and file-size savings statistics.
- Configurable maximum image quality and remembered settings.
- Broader mobile and desktop compatibility testing.
- Optional locally hosted encoder resources to reduce reliance on external CDNs.
- Potential WooCommerce integration.

## Contributing

Bug reports, feature requests and pull requests are welcome. For a bug report, include the browser, device, input format, selected settings and steps to reproduce the issue. Avoid sharing private or sensitive images.

## License

The project's own source code is available under the [MIT License](LICENSE). Third-party libraries are subject to their respective licenses.

## Magyar összefoglaló

A PRIME WebP Optimizer egy ingyenes, nyílt forráskódú böngészős képoptimalizáló. Webshopokhoz és tartalomgyártáshoz készült: több kép egyidejű átméretezése, WebP-konvertálása, fájlméretkorlát beállítása és ZIP-letöltés egyetlen felületen. A képfeldolgozás helyben történik; szükség esetén a böngésző külső CDN-ről tölti be a WebP-kódolót. A projekt fejlesztés alatt áll, a visszajelzéseket szívesen fogadjuk.

**[Az alkalmazás megnyitása](https://ipolyszogicsanad-svg.github.io/prime-webp-optimizer/)**

---
A PRIMEXMEDIA project.
