---
title: JBR Processor
description: "An app that filters patient records and generates monthly reports in an existing Excel template."
status: live
category: Software
featured: true
cardImage: "./jbr-processor-homepage.webp"
cardImageAlt: "JBR Workbook Processor homepage with an Excel workbook upload panel"
publishedAt: 2026-12-07
tags: [Astro, FastAPI, Excel, Automation]
demoUrl: "https://jbr.vomerlabs.com/"
repositoryUrl: https://github.com/vomerlabs/jbr-processor
relatedNotes: [building-jbr-processor]
---

A friend needed a simpler way to prepare their monthly patient reports. They already had an Excel workbook for the job, but each month they still had to filter the patient records, calculate the totals, and enter the results into the report by hand.

I built the **JBR Processor** to automate those steps while keeping the Excel template my friend already used. The idea was to upload the workbook, pick the reporting period, and download an Excel file with the matching records and updated report totals.

## Building a report from filtered records

The app accepts one or more Excel files that use the JBR template. If the records are spread across several files, the app combines them and uses the first workbook as the template for the report layout, formatting, and print settings.

The user picks a start and end date, and the app filters records by their **Date Transmitted**. They can also narrow the results by diagnosis code (ICD-10) on individual sheets. Before the report is generated, the app shows how many records will be included and how many were left out because of the date range, the selected codes, or missing or invalid dates. If a count looks off, the user can adjust the filters and preview the results again.

Once the selection looks right, the app builds the filtered workbook, updates the reporting period on the summary sheets, and runs validation before making the file available to download. The output keeps all nine sheets, so my friend can open it in Excel and review the report in the format they already know.

## Keeping the original Excel template

The report has four sheets for records and five for summaries. Those sheets are tied together by formulas. When the app pulls out a month’s worth of records, the totals move to a different row, and the summaries need to follow them. The app rebuilds those references and recalculates the workbook before download.

I also wanted it to be easy to check a different period. If my friend picks the wrong dates or needs a second report for a specific set of codes, they can change the filters and generate another report from the same upload. The original workbook stays intact.

## JBR Processor is now in use

We’ve tested JBR Processor, and my friend now uses it to prepare their monthly patient reports. The app takes care of filtering the records and calculating the totals. My friend can go straight to reviewing the finished report in the Excel template they already know.

## Try the demo with sample workbooks

<a href="https://jbr.vomerlabs.com" target="_blank">Open the JBR Processor demo</a> and upload either example workbook. Each has 100 fictional records on each of its four input tabs, for 400 records total. On every input tab, the records are split evenly between the two months.

- <a href="/projects/jbr-processor/jbr-reference-demo.xlsx" download>Download the January–February 2026 example workbook</a>
- <a href="/projects/jbr-processor/jbr-reference-demo-2.xlsx" download>Download the February–March 2026 example workbook</a>

To try merging, upload both workbooks and select February 1–28. The preview should show 400 February records across the four input tabs. You can narrow those results further by selecting a diagnosis code.
