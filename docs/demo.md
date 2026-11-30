# Five-minute TenderScope demo

Use the reviewed 5–14 November 2026 data. Prepare the local report using
[the Power BI guide](powerbi.md). The demo can run from a saved snapshot.

1. **Scope.** TenderScope queries TED for notices with Polish buyers and IT-related
   CPV codes (`72*`). The unit of analysis is one publication ID.
2. **Data flow.** Show [the diagram](architecture.md), then follow one run ID
   across raw TED pages, the three Silver tables, and a Gold summary. The
   completion marker helps consumers distinguish published batches from partial ones.
3. **Failure and recovery.** TED reported 120 matches but returned 97 when pages
   were ordered by date. The quality guard stopped publication. Sorting by
   publication number recovered all 120 in the supervised retry. The backfill
   left the incremental watermark at 14 November. See [the pilot investigation](backfill.md).
4. **Power BI.** Open the overview and show 173 notices over ten covered days.
   Select a CPV and explain why a notice with multiple codes counts once in the
   overall total. Show 14 November as a verified zero and open the details page
   to trace a publication to its source run.
5. **Delivery.** Show a successful CI run and the approved Azure deployment.
   Explain that GitHub uses OIDC, with separate identities for deployment,
   starting the job and running it. The date window is chosen manually.

The sample illustrates the pipeline and date coverage. Ten days is too short
for market trend claims, and buyer counts are based on names from the source.

## Keep the demo reproducible

Before retiring Azure, save the reviewed Bronze and Silver inputs from
[the history walkthrough](history.md), the built history folder including
`_SUCCESS.json` and `catalog.json`, and the Git commit or tag for the demo.
Keep the archive outside the working checkout and try restoring it once.

To restore, extract the inputs, use the matching catalog, and run the history
builder with a new output directory. If the built snapshot is already archived,
point `scripts/prepare_powerbi.py --snapshot` at the extracted snapshot and use
a new `--output` folder. Open the generated PBIP in Desktop and select **Refresh**.
