---
title: Building JBR Processor
description: "How I turned a manual Excel reporting workflow into an app."
publishedAt: 2026-12-07
draft: false
tags: [Astro, Excel, LibreOffice, Python]
relatedProjects: [jbr-processor]
---

A friend was using the same Excel workbook every month to prepare patient reports. They had to filter the records, recalculate the totals, and enter the figures into the report by hand. I built JBR Processor to handle those steps and give them back a workbook they could review and print the way they already did.

## Previewing the records before building the report

I built the frontend with Astro and the workbook processing with FastAPI. After an upload, the app reads the transmission dates and diagnosis codes. That gives it enough information to preview the counts for each sheet before it rebuilds the report. I wanted my friend to be able to spot an unexpected count, adjust the filters, and check again using the same upload.

The preview shows how many records fall outside the date range or are excluded by the diagnosis code filters. It also counts records with missing or invalid dates. Those rows can explain why the report includes fewer records than the workbook they uploaded.

## Fixing formulas when totals move

The template has four sheets for records and five for reports. When the app writes a smaller set of records into a sheet, the grand total moves up. If it moves from row 104 to row 24, the sum has to end at row 23, and the report formulas need to read the total from its new location.

I used openpyxl to rebuild the sheets, resize the sum ranges, and update the report formulas. I also replaced references to a separate workbook with references inside the generated file and updated the reporting period on each summary sheet.

## Recalculating the workbook while preserving the layout

I didn’t know LibreOffice had a headless mode before building this. It gave the app a way to calculate the formulas on the server. In testing, the workbook LibreOffice saved had changes to the layout, so I used it to recalculate a temporary copy. The app copies the calculated values into the workbook built by openpyxl, keeping its formulas, formatting, and print settings.

Before making the report available, JBR Processor checks that it contains the selected records, verifies the input totals, and looks for formula errors. My friend now uses the app for their monthly reports. They can go from choosing the date range to reviewing the finished workbook in Excel.
