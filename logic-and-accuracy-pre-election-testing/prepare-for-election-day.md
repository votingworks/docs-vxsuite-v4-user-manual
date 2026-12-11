# Clean Up After L&A

After logic and accuracy (L&A) testing, clear the test results from VxAdmin and put every device into official ballot mode for election day.

## Remove CVRs from VxAdmin

When L&A testing is complete, clear VxAdmin of cast vote records (CVRs) to prepare for election day:

* [ ] Select `Tally` from the side menu
* [ ] Select `Remove All`
* [ ] Select `Remove All CVRs` in the popup confirmation screen

<div><figure><img src="../.gitbook/assets/vxadmin-tally-screen-with-cvrs-remove-all-highlighted.png" alt="VxAdmin Tally screen with CVRs loaded and the Remove All button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-remove-all-cvrs-modal-highlighted.png" alt="VxAdmin Remove All CVRs confirmation dialog, with the Remove All CVRs button highlighted" width="375"><figcaption></figcaption></figure></div>

## Toggle VxScan to Official Ballot Mode

If you used test ballot mode to conduct your L&A, be sure to put VxScan into official ballot mode:

* [ ] Insert the election manager card into VxScan
* [ ] Select `Official Ballot Mode`

If you used official ballot mode to conduct your L&A, reset VxScan for election day:

* [ ] Insert the election manager card into VxScan
* [ ] Select `Test Ballot Mode`
* [ ] Select `Official Ballot Mode`

Then:

* [ ] Remove the election manager card

VxScan should be in official ballot mode: there should be no orange "Test Ballot Mode" banner, "Polls Closed" should be displayed, and the "Sheets Scanned" count should be 0.

<div><figure><img src="../.gitbook/assets/vxscan-em-official-ballot-mode-button.png" alt="VxScan Election Manager Menu configuration tab with the Official Ballot Mode button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxscan-polls-closed-initial.png" alt="VxScan Polls Closed screen in official ballot mode with 0 sheets scanned." width="375"><figcaption></figcaption></figure></div>

{% hint style="warning" %}
A USB drive is required to use VxScan on election day. After testing, you may re-insert the USB drive used during testing or a new USB drive into the USB port and seal the machine until a poll worker accesses it on election day. If official ballot mode was used, VotingWorks strongly recommends using a new USB drive for election day.
{% endhint %}

## Toggle All Devices to Official Ballot Mode

If you used test ballot mode to conduct your L&A, be sure to put all devices into official ballot mode. Toggle the ballot mode on the election manager menu for VxScan, VxMark, or VxMarkScan or on the `Settings` page for VxCentralScan or VxPrint.

<figure><img src="../.gitbook/assets/vxmark-em-menu-official-ballot-mode-highlighted.png" alt="Election Manager Menu with the Official Ballot Mode button highlighted" width="188"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/vxcentralscan-em-settings-official-ballot-mode-button.png" alt="VxCentralScan Settings screen in test ballot mode with the Official Ballot Mode button highlighted." width="375"><figcaption></figcaption></figure>

If you used official ballot mode to conduct your L&A, toggle to test ballot mode and back to official ballot mode to reset counters.
