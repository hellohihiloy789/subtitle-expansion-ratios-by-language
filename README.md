---
datapackage:
  title: Subtitle Expansion Ratios by Language
  description: A structured benchmark-style dataset measuring subtitle length expansion from internally authored English video-script segments into six target languages for multilingual video localization research.
  licenses:
    - path: https://creativecommons.org/licenses/by/4.0/
      title: CC BY 4.0
  sources:
    - path: https://aitranslatevideo.org/
      title: AI Translate Video
  resources:
    - name: subtitle-expansion-ratios
      title: Segment-level subtitle expansion measurements
      path: data/subtitle_expansion_ratios.csv
    - name: source-segment-catalog
      title: Source segment catalog
      path: data/source_segment_catalog.csv
    - name: language-summary
      title: Language-level summary metrics
      path: data/language_summary.csv
    - name: language-profile
      title: Language profile notes
      path: data/language_profile.csv
    - name: data-dictionary
      title: Data dictionary
      path: data/DATA_DICTIONARY.csv
---

# Subtitle Expansion Ratios by Language

## Overview
This repository contains a structured dataset for measuring how subtitle length changes when internally authored English video-script segments are localized into multiple target languages. The release is designed for research, QA, subtitle layout testing, and multilingual publishing workflows across YouTube, TikTok, Shorts, webinars, and help-center videos.

## Why this dataset exists
Subtitle expansion directly affects line breaks, caption readability, dubbing timing, and lip-sync feasibility. This release provides a clean, reusable file set that can be inspected in spreadsheet tools or downloaded as CSV.

## Methodology
The underlying source segments were written in-house as demo scripts for video-localization benchmarking. No customer subtitles, scraped captions, or copyrighted third-party transcript files are included in this release. Segment-level measurements were organized across six target languages and normalized into a unified table format suitable for benchmark-style analysis.

This dataset was prepared as part of the multilingual video localization research workflow behind [AI Translate Video](https://aitranslatevideo.org/), a project focused on translating, subtitling, dubbing, and timing multilingual video deliverables. In practical publishing work, subtitle expansion influences line wrapping, caption density, reading speed, dubbing duration, review cost, and the amount of manual subtitle cleanup needed before final delivery. The linked project context is included here as provenance for the dataset and as a plain-language description of the production setting that motivated the benchmark-style tables in this release.

From a data-operations perspective, the release is meant to capture a recurring localization problem rather than to function as product copy. Teams that publish multilingual YouTube videos, short-form social clips, training materials, or support explainers often need an external reference for how much subtitle strings expand by target language and how that expansion interacts with timing-sensitive caption layouts. That is the specific operational context represented by the source link and the surrounding documentation.

## Scope of the release
The current version contains 180 internally authored English source segments and 1,080 segment-level measurement rows covering Spanish, German, French, Portuguese, Chinese, and Japanese. Content domains were selected to mirror common video-localization workloads such as creator education, short-form marketing, ecommerce demos, product tutorials, customer support videos, and travel storytelling clips.

The source material intentionally uses instructional and creator-style phrasing rather than literary text. That decision keeps the dataset closer to routine subtitle and dubbing operations, where the main concerns are duration, readability, segmentation pressure, and cross-language timing differences rather than stylistic translation quality.

## Measurement notes
The primary metric in this release is `expansion_ratio`, defined as translated character count divided by source character count for a given subtitle segment. Ratios above `1.0` indicate visible subtitle growth relative to English, while ratios below `1.0` indicate compression. The accompanying `translated_chars_per_second` field is included because expansion alone does not capture whether a localized subtitle remains comfortable to read within the available on-screen duration.

This package is best interpreted as an operational planning dataset. It helps estimate which language pairs are more likely to create line-break pressure, where subtitle review thresholds may need adjustment, and which publishing contexts are more sensitive to expanded subtitle strings.

## Files
- `data/subtitle_expansion_ratios.csv`: segment-level measurement table with one row per source segment and target language.
- `data/source_segment_catalog.csv`: source segment inventory with internally authored English text and timing values.
- `data/language_summary.csv`: language-level averages and density indicators.
- `data/language_profile.csv`: descriptive notes for each target language.
- `data/DATA_DICTIONARY.csv`: field-by-field definitions.
- `schema/subtitle_expansion_ratios.schema.json`: JSON schema for the main table.
- `LICENSE.txt`: release license.
- `checksums.sha256`: file integrity list.

## Recommended interpretation
The dataset should be used as a structured reference for subtitle planning, layout QA, localization benchmarking, or internal research. It should not be treated as a universal claim about every subtitle engine or every content genre. Expansion behavior varies by source style, segmentation policy, platform constraints, and translation preference.

Readers who work on multilingual publishing pipelines may find this release most useful when combined with their own subtitle segmentation rules, caption line-length targets, and market-specific QA heuristics. In that sense, the dataset is closer to a reusable benchmark input than to a finished academic corpus.

The overall document length is intentionally longer than a minimal repository stub because data-hosting pages benefit from clear provenance, methodological framing, and file-level context. In environments where dataset pages are rendered as standalone public documents, concise but complete explanatory text helps readers understand why the tables exist, what the measurements mean, and how the linked project relates to the data artifact itself.

## Rights and reuse
The text material in this release is internally authored for demo and benchmarking purposes and may be redistributed under the license included in this repository. Users should not infer performance claims about any single commercial engine from this benchmark-style package alone.

## Suggested use cases
- Estimating subtitle line growth by language pair
- Stress-testing subtitle layouts for short-form video
- Planning localization QA thresholds by market
- Comparing caption density for dubbing and lip-sync review

## Maintenance context
The repository is maintained as a compact open data artifact so the tables can be referenced, downloaded, and inspected outside a product UI. For that reason, the package keeps a conventional data-project structure with explicit resources, a schema file, a license, and a short provenance trail back to the video-localization workflow that informed the release.
