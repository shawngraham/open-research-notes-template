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
Upload or create Markdown (`.md`), image (`.png`, `.jpg`), 3D (`.glb`), audio ('.mp3'), video ('.mp4', if they're small), and map (`.csv` / `.geojson`) files inside `content/`:

- **Link notes:** `[[Other Note]]` or `[[other-note|Custom text]]`
- **Embed image:** `![Caption](photo.png)` or `![[photo.png|Caption]]`
- **Embed 3D model:** `![Caption](model.glb)` or `![[model.glb|Caption]]` *(keep uploads under 25 MiB, or paste an `https://` link to an external `.glb`)*
- **Embed map:** `![Caption](locations.csv)` or `![[locations.csv|Caption]]` *(CSV must include `lat` and `lon` columns in decimal degrees; blank/`NA` rows are skipped)*
- **Embed audio:** `![[field-recording.mp3|Morning birdsong]]` or `![Synth sketch](audio/sketch-01.wav)`
- **Embed video:** `![[interview4.mp4]]` 

You can indicate, if you wish, what stage your notes are at by using these values: 'seedling', budding', or 'evergreen', in a note's metadata, eg:

```yaml
---
title: "A thought about knowledge graphs"
stage: budding
date: 2026-12-03
tags: [archaeology, spatial]
---
```

Each time you commit file(s) to this repository, you trigger the rebuild process. Your new files will show up in the garden after a few moments.

**Your garden will be at:** https://your-user-name.github.io/name-of-your-garden-repository.

(The github.com _repository_ is like a box of legos with the instructions; github.io is the _finished lego set_.)

## How this all works

A series of python files in the `.garden` folder read your `content/` folder and apply templates to them. The repo is configured automatically to run `serendipity.py` then `galaxy.py` then `build.py`. The first (`serendipity.py` reads the notes and uses embeddings to work out likely similarity; above a certain threshold, a clearly defined new section is added to each note with link(s) to the most similar notes. Then, `galaxy.py` uses embeddings to visualize the conceptual space of the entire collection and the location within that space of a particular note; it creates a kind of 'galaxy' visualization (inspired by [the Open Syllabus Project](https://galaxy.opensyllabus.org/). Finally, `build.py` creates the actual website.

**If you don't want the serendipitous links and/or the galaxy view** you can turn this off by commenting out / removing the lines in `.github/workflows/deploy.yml`:

```yml
      - name: inject similarities
        env:
          BASE_PATH: ${{ steps.pages.outputs.base_path }}
        run: python .garden/serendipity.py --sim-threshold 0.75 --dissim-threshold 0.05

      - name: build galaxy
        env:
          BASE_PATH: ${{ steps.pages.outputs.base_path }}
        run: python .garden/galaxy.py
```

Then remove the relevant navigation element from the `build.py` script:

```html
      <nav class="site-nav">
        <a href="{site_url('')}">Notes</a>
        <a href="{site_url('map.html')}">Map</a>
        <a href="{site_url('graph.html')}">Graph</a>
        <a href="{site_url('tags.html')}">Tags</a>
```


### Building locally

You can build this locally and take everything in the resulting `_site` folder and put it online wherever you want.

If you download this repo to your own computer, you have to enable your finder/windows explorer to show you dot files ie, it's a hidden folder. So make hidden folders visible. The files that do the building are in the `.garden` folder. 

Download this repo. Then, assuming you have Python installed on your machine:

### One-time local install
`pip install markdown sentence-transformers pyyaml umap-learn`

### Preview similarity score distribution & proposed links without changing files
`python .garden/serendipity.py --dry-run`

### Inject Auto-Serendipity sections with custom thresholds
`python .garden/serendipity.py --sim-threshold 0.42 --dissim-threshold 0.12`

### Remove all Auto-Serendipity sections if you ever want to reset
`python .garden/serendipity.py --clean`

### Build the galaxy view
`python .garden/galaxy.py`

### Remove or add 'graph' or 'map' from the finished garden
Easiest way to do that is just to remove the graph or map from the nav bar in `build.py` line 385 or so:

```
      <nav class="site-nav">
        <a href="{site_url('')}">Notes</a>
        <a href="{site_url('map.html')}">Map</a>
        <a href="{site_url('graph.html')}">Graph</a>
        <a href="{site_url('tags.html')}">Tags</a>
```

### Preview the built site locally 
```bash
python .garden/build.py && python -m http.server -d _site
```



## updates:
+ Original: SG, Dec 3 2026.
+ Serendipity engine: SG, Dec 4, 2026
+ Demo note cards with observations relating to antiquities trade: SG, Dec 4, 2026
+ Galaxy view: SG, Dec 13, 2026

