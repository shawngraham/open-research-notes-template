# Research Notes Template

## A kind of digital garden

No local software installation required—everything works directly in your browser on GitHub.

A 'garden' metaphor is appropriate because your notes are always _growing_. 

## 1. Create & Turn On Your Site
1. Click **Use this template → Create a new repository**.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.

## 2. Personalize `config.yml`
Click `config.yml` → click the pencil icon → update `title`, `description`, and `author` → **Commit changes**.

## 3. Grow Your Garden in `content/`
Upload or create Markdown (`.md`), image (`.png`, `.jpg`), 3D (`.glb`), and map (`.csv` / `.geojson`) files inside `content/`:

- **Link notes:** `[[Other Note]]` or `[[other-note|Custom text]]`
- **Embed image:** `![Caption](photo.png)` or `![[photo.png|Caption]]`
- **Embed 3D model:** `![Caption](model.glb)` or `![[model.glb|Caption]]` *(keep uploads under 25 MiB, or paste an `https://` link to an external `.glb`)*
- **Embed map:** `![Caption](locations.csv)` or `![[locations.csv|Caption]]` *(CSV must include `lat` and `lon` columns in decimal degrees; blank/`NA` rows are skipped)*

You can indicate, if you wish, what stage your notes are at by using these values: 'seedling', budding', or 'evergreen', in a note's metadata, eg:

```yaml
---
title: "A thought about knowledge graphs"
stage: budding
date: 2026-12-03
tags: [archaeology, spatial]
---
```


SG, Dec 3 2026.
