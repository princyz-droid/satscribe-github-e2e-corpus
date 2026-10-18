# Tables, lists, and inline controls {#tables-lists}

Exercise table rendering, nested lists (3-space indent normalization), and [!UICONTROL] inside cells.

## Comparison table {#comparison-table}

| Step | Action | Control |
|------|--------|---------|
| 1 | Open ingest folder | **[!UICONTROL Browse]** |
| 2 | Select files | **[!UICONTROL Upload]** |
| 3 | Monitor job | **[!UICONTROL Refresh]** |

Alignment and pipes should survive PDF generation.

## Nested lists {#nested-lists}

- Top-level item with [!DNL Northstar Sync]
   - Nested item (three-space indent → four-space fix)
      - Deep nested item (six-space indent)
- Second top-level item

## Inline code and emphasis

Run `northstar-cli ingest --folder /demo` after saving. Combine *emphasis*, **strong**, and `monospace` in one sentence.

## Second figure {#second-figure}

![Secondary asset thumbnail](assets/placeholder.png)

**CORPUS_SENTINEL_TABLES** — end of tables-and-lists fixture.
