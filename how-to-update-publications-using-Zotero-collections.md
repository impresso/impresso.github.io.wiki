A GitHub workflow with a `workflow_dispatch` trigger updates Zotero bibliographic data on the website.
Behind the scenes, a Node.js script downloads bibliographic references from Zotero collections and places them in the correct location.

## Running locally

Make sure you have a valid Zotero API token set in your environment:

To run locally, please make sure you have ZOTERO_TOKEN in your environment
```bash
EXPORT ZOTERO_TOKEN=xyx
```

update Node.js dependencies:

``` bash
cd scripts/nodejs
npm i
```
Run the script zotero.js. For example, to download scientific publications:

```bash
node zotero.js download-collection \
  1486708 SPFKFKMN ../../_data/scientificPublications.json
```
Here is the full set of collections currently in use:

```bash

node zotero.js download-collection \
  1486708 C7S6LPL3 ../../_data/blogpostsWebpages.json

node zotero.js download-collection \
  1486708 UK7WNFH7 ../../_data/datasets.json

node zotero.js download-collection \
  1486708 RVP6XIZH ../../_data/code.json

node zotero.js download-collection \
  1486708 3J5A5AW4 ../../_data/models.json

node zotero.js download-collection \
  1486708 8PHTET8E ../../_data/academicPresentations.json

node zotero.js download-collection \
  1486708 YUWRM6DD ../../_data/publicOutreach.json

node zotero.js download-collection \
  1486708 AB2KZVJ6 ../../_data/teaching.json

node zotero.js download-collection \
  1486708 VFAQE25Y ../../_data/impressoEvents.json


node zotero.js download-collection \
  1486708 WXFHF9MM ../../_data/mediaCoverage.json
```
 
## Pages Using These Bibliographies

Pages displaying these bibliographies are located in this repository `./pages/outputs`.
Their filenames (without extension) must match the `bib_json_name field` in the page front matter:

For example:


```md 
---
title: 'Presentations'
layout: publications
permalink: /outputs/presentations/
parentUrl: /outputs/
bib_json_name: presentations
---
```

## Updating the Navigation

If you need to update or change the navigation structure, edit the `_data/navigation.yaml` file. Example:

```yaml
- title: 'Outputs'
        url: /outputs/
        links:
          - title: 'Publications'
            url: /outputs/
          - title: 'Code overview'
            url: /outputs/code-overview/
          - title: 'Presentations'
            url: /outputs/presentations/
          - title: 'Datasets'
            url: /outputs/datasets/
```