FUTURE_PE_01 — Task 1: AI-Powered YouTube Script & Thumbnail Generator

Overview

This repo contains assets for Task 1 of the Prompt Engineering internship: a 4-step prompt chain that generates YouTube titles, a script, thumbnail ideas, and image prompts for a video in the "Sustainable Living Tips" niche.

Files

- prompt-chain.md — prompt chain, generated titles, detailed outline, and full ~1,000-word script.
- checklist.md — printable checklist (markdown) for the 10 eco-hacks.
- checklist.svg — printable SVG checklist (ready for export to PDF/PNG).

Quick next steps

1. Convert `checklist.svg` to PDF/PNG locally (examples below).

- Using Inkscape:

```powershell
inkscape checklist.svg --export-type=pdf --export-filename=checklist.pdf
inkscape checklist.svg --export-type=png --export-filename=checklist.png
```

- Using ImageMagick:

```powershell
magick convert checklist.svg checklist.png
magick convert checklist.svg checklist.pdf
```

2. Generate the thumbnail image: copy the DALL·E prompt from `prompt-chain.md` into your image generator (requires API/key).

3. Create the video: copy the full script from `prompt-chain.md` into your video tool (Pictory, InVideo, Canva, CapCut) and follow the Video creation quick steps in that file.

How to push this repo to GitHub (optional)

1. Create a new empty repository on GitHub (do not initialize).
2. Add the remote and push:

```powershell
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

Contact

If you want, I can: generate the thumbnail (requires API key), produce a PDF checklist locally (requires Inkscape/ImageMagick), or open a PR template for future tasks.
