---
title: Ingest digital assets into [!DNL Northstar Platform]
description: SatScribe-authored rich-dialect fixture (macros, admonitions, media, tables).
feature: Asset Ingestion, Metadata, Upload, Renditions
role: User, Admin
product: Northstar Platform
cloud: hosted
doc-id: 7f3a9c12-4b5e-4d1a-9c88-001122334455
mini-toc-levels: 2
---

# Ingest digital assets into [!DNL Northstar Platform] {#ingest-assets}

Use **[!UICONTROL Create]** > **[!UICONTROL Files]** in the [!DNL Assets] console, or drag files from your desktop. Breadcrumb trail: Console > Settings > **[!UICONTROL Asset folders]**.

[!BADGE Preview]{type=Informative url="https://example.com/northstar/releases"}

## Supported upload paths {#upload-paths}

| Method | When to use | Persona |
|--------|-------------|---------|
| Web console | Occasional uploads | All users |
| Upload API | Scripted ingest | Developer |
| Desktop sync | Low-volume desktop workflows | Administrator |
| Bulk job | Large migrations | Administrator |

### Sample configuration

```python {line-numbers="true" start-line="1"}
# Corpus fixture — attributes stripped before Pandoc
BUCKET = "northstar-ingest"
MAX_CHUNK_MB = 500
```

## Callouts (PDF admonition boxes) {#callouts}

Each block below maps to `admonitions.lua` / `satscribe-*` LaTeX environments.

>[!NOTE]
>
> **CORPUS_SENTINEL_NOTE** — Notes can span multiple lines and include inline **bold** and `code`.

>[!TIP]
>
> **CORPUS_SENTINEL_TIP** — Tips may include numbered follow-ups:
>
> 1. Verify folder permissions.
> 1. Confirm renditions finished.

>[!IMPORTANT]
>
> **CORPUS_SENTINEL_IMPORTANT** — Long filenames may be shortened when published to a CDN profile.

>[!WARNING]
>
> **CORPUS_SENTINEL_WARNING** — Do not upload credentials or license keys into shared sandbox folders.

>[!CAUTION]
>
> **CORPUS_SENTINEL_CAUTION** — Deleting a folder removes partially uploaded chunks for in-flight uploads.

## Video and related content {#video-related}

>[!VIDEO](https://example.com/media/northstar-upload-overview)

>[!MORELIKETHIS]
>
> - [Merge set overview](../02-merge-set/getting-started.md)
> - [YAML edge case](../07-edges/yaml-heavy.md)
> - [External glossary](https://example.com/docs/glossary)

## Collapsible detail {#collapsible}

+++Advanced chunk upload behavior
When a large file fails mid-upload, the client retries from the last acknowledged byte offset. Operators can inspect queue depth from **[!UICONTROL Monitoring]** > **[!UICONTROL Ingest jobs]**.
+++

## Figures {#figures}

![Workflow diagram for [!DNL Northstar Platform] ingest](assets/workflow-diagram.png)

![Placeholder icon](assets/placeholder.png)

## Legacy heading cleanup {#legacy-heading}

## Metadata checklist<a id="metadata-checklist-legacy"></a> {#metadata-checklist}

- Title and description match YAML frontmatter.
- `doc-id` preserved for traceability.
- Relative `assets/` paths resolve after `fetch_github_files`.
