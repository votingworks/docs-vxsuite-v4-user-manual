# Reports

Use the VxAdmin `Reports` screen to review, print, and export election results and ballot counts.

## Full Election Tally Report

To review results:

* [ ] Select `Reports` from the side menu
* [ ] Select `Full Election Tally Report`

<figure><img src="../.gitbook/assets/vxadmin-reports-full-election-tally-highlighted.review.png" alt="VxAdmin Election Reports screen with the Full Election Tally Report button highlighted" width="375"><figcaption></figcaption></figure>

After you select `Full Election Tally Report`, a preview of the report appears.

Select `Print Report` to print the report, `Export Report PDF` to save the election tally report to a USB drive as a .pdf file, or `Export Report CSV` to save the election tally report to a USB drive as a .csv file. Files are saved to a `reports/` folder on the USB drive.

<figure><img src="../.gitbook/assets/vxadmin-full-election-tally-report-actions-highlighted.review.png" alt="VxAdmin Full Election Tally Report preview with the Print and Export action buttons highlighted" width="375"><figcaption></figcaption></figure>

{% hint style="info" %}
The tally report includes any total write-in count of one or more in a contest. If a specific write-in candidate has enough votes to be considered in the outcome of a contest, the report lists that candidate and their vote total. The tally report doesn't list every write-in adjudicated—the write-in adjudication report has the full list.
{% endhint %}

## Tally Report Builder

The tally report builder allows you to create custom reports. These reports can be filtered or reported by precinct, district, ballot style, and more. To navigate to the tally report builder, select `Tally Report Builder` from the "Election Reports" screen.

<figure><img src="../.gitbook/assets/vxadmin-reports-tally-report-builder-highlighted.review.png" alt="VxAdmin Election Reports screen with the Tally Report Builder button highlighted." width="375"><figcaption></figcaption></figure>

To create a filtered and/or grouped report:

* [ ] Select `Add Filter`
* [ ] Select a filter type, e.g., ballot style, voting method, or precinct
* [ ] Specify any specific ballot style(s), voting method(s), or precinct(s)
* [ ] If needed, select `Add Filter` to add an additional filter
* [ ] Select how you'd like the report grouped under "Report By"
* [ ] Select `Generate Report`

<div><figure><img src="../.gitbook/assets/vxadmin-tally-report-builder-add-filter-highlighted.review.png" alt="VxAdmin Tally Report Builder with no filters added and the Add Filter button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-tally-report-builder-filter-dropdown-open.review.png" alt="VxAdmin Tally Report Builder with a new filter's type dropdown open listing ballot style, batch, precinct and more." width="375"><figcaption></figcaption></figure></div>

<figure><img src="../.gitbook/assets/vxadmin-tally-report-builder-generate-highlighted.review.png" alt="VxAdmin Tally Report Builder with a precinct filter and ballot style grouping set and Generate Report highlighted." width="375"><figcaption></figcaption></figure>

To print or export the report, select `Print Report`, `Export Report PDF`, or `Export Report CSV`.

<figure><img src="../.gitbook/assets/vxadmin-tally-report-builder-actions-highlighted.review.png" alt="VxAdmin Tally Report Builder after generating a report with the Print, Export PDF and Export CSV buttons highlighted." width="375"><figcaption></figcaption></figure>

If your election redacts results for contests with few ballots, the report shows those contests as redacted. To create an unredacted report, before you select `Generate Report`:

* [ ] Under "Options", select `Redact results with fewer than 10 ballots` to clear it

<figure><img src="../.gitbook/assets/vxadmin-tally-report-builder-redact-checkbox-highlighted.png" alt="VxAdmin Tally Report Builder with a precinct filter set and the Redact results with fewer than 10 ballots checkbox highlighted." width="375"><figcaption></figcaption></figure>

## Ballot Count Reports

Ballot count reports show the number of ballots cast. The ballot count report builder enables you to generate custom reports by precinct, district, ballot style, and more. An example of the precinct ballot count report is on the right.

<div><figure><img src="../.gitbook/assets/vxadmin-reports-ballot-count-section-highlighted.review.png" alt="VxAdmin Election Reports screen with the Unofficial Ballot Count Reports buttons highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-ballot-count-report-precinct.review.png" alt="VxAdmin Precinct Ballot Count Report preview with print and export buttons above a per-precinct totals table." width="375"><figcaption></figcaption></figure></div>

## Write-In Adjudication Report

The write-in adjudication report presents how all write-ins were adjudicated and the count of votes for write-in candidates.

To print the report, select `Write-In Adjudication Report`. An example of the write-in adjudication report is on the right.

<div><figure><img src="../.gitbook/assets/vxadmin-reports-write-in-adjudication-highlighted.review.png" alt="VxAdmin Election Reports screen with the Write-In Adjudication Report button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-write-in-adjudication-report.review.png" alt="VxAdmin Write-In Adjudication Report preview listing write-in totals per contest." width="375"><figcaption></figcaption></figure></div>
