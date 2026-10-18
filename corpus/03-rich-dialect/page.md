---
title: Ingest digital assets into [!DNL Northstar Platform]
description: SatScribe-authored fixture for enterprise markdown dialect (macros, admonitions, tables, images).
feature: Asset Ingestion, Metadata, Upload
role: User, Admin
doc-id: 7f3a9c12-4b5e-4d1a-9c88-001122334455
---

# Ingest digital assets into [!DNL Northstar Platform] {#ingest-assets}

[!DNL Northstar Platform] accepts many file types from local folders and network shares. Uploaded binaries can trigger metadata extraction, rendition generation, and workflow steps configured per folder.

This page is **original SatScribe test content** (not copied from any vendor doc repo). It exercises the same structural patterns production docs often use.

## Upload methods {#upload-methods}

| Method | When to use | Primary persona |
|--------|-------------|-----------------|
| Web console | Occasional uploads, drag-and-drop | All users |
| Upload API | Scripted or dynamic ingest | Developer |
| Desktop sync client | Low-volume desktop workflows | Administrator |
| Bulk ingest job | Large migrations | Administrator |

>[!IMPORTANT]
>
>Files with names longer than 100 characters may be shortened automatically when published to a CDN profile. Keep names concise for repeatable PDF output in evals.

>[!NOTE]
>
>Paused uploads resume from the last completed chunk when the network stabilizes. Partial uploads are removed if you cancel before completion.

>[!WARNING]
>
>Do not upload credentials, license keys, or personal data into shared sandbox folders used for integration tests.

## Console upload {#console-upload}

1. In the [!DNL Assets] view, open the destination folder.
1. Click **[!UICONTROL Create]** > **[!UICONTROL Files]** and select one or more files.
1. Confirm the upload progress bar reaches 100% before running merge or site builds.

![Workflow diagram](assets/placeholder.png)

### Metadata checklist {#metadata-checklist}

- Title and description fields match the YAML frontmatter above.
- Optional `doc-id` is preserved for traceability in exports.
- Relative image paths under `assets/` resolve after fetch and localize.
