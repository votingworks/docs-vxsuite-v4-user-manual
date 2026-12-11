# Tally Results

{% hint style="info" %}
These steps must be completed by an election manager.
{% endhint %}

To tally results, load the cast vote records (CVRs) from each VxScan or VxCentralScan USB drive into VxAdmin.

* [ ] Select `Tally` from the side menu
* [ ] Select `Load` to begin loading cast vote records
* [ ] Insert a USB drive containing CVR exports from VxScan or VxCentralScan
* [ ] If there are multiple exports, identify the correct export(s) by polling place, timestamp, or CVR count
* [ ] Select the CVR export(s) you want to load
* [ ] When you're done loading CVRs for now, select `Done`
* [ ] Back on the list of polling places, confirm that each polling place shows as loaded with the expected number of CVRs

After you select `Tally`, VxAdmin shows the list of polling places in your election. After you insert the USB drive, the screen displays the list of all CVR exports on it. Often there is only one export. After you select a CVR export, it should show as "Loaded".

After loading all CVRs, there should typically be results loaded for every single polling place. You may use the progress bar under "Locations" and the summary statistics next to "Scanners" and "CVRs" to monitor your progress.

<div><figure><img src="../.gitbook/assets/vxadmin-tally-screen-empty-highlighted.png" alt="VxAdmin Tally screen on the Cast Vote Records tab with no CVRs loaded for any location, with the Load button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-load-cvrs-load-highlighted.png" alt="Load CVRs screen listing a CVR export found on the USB drive with its Load button highlighted" width="375"><figcaption></figcaption></figure></div>

<div><figure><img src="../.gitbook/assets/vxadmin-cvrs-loaded-highlighted.png" alt="Tally screen after loading, with the CVR export marked Loaded and the Done button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-tally-screen-with-cvrs.png" alt="Tally screen listing polling places with CVRs loaded for North Lincoln" width="375"><figcaption></figcaption></figure></div>

You may search the list of polling places by typing in the "Search Locations" bar. You may also filter the list of polling places to only those that have already been loaded by selecting `Loaded` or only those that have not been loaded by selecting `Pending`.

To load CVRs from another USB drive:

* [ ] Eject the USB drive
* [ ] Insert the next USB drive
* [ ] Select `Load`
* [ ] Select the CVR export(s) you want to load
* [ ] Select `Done`

Repeat these steps for each remaining USB drive.

Select a polling place to view all of its associated CVR exports. For each CVR export, the list shows the number of CVRs, the loading time, and the ID of the scanner. To remove an export from VxAdmin, select the trash can icon next to it.

<div><figure><img src="../.gitbook/assets/vxadmin-tally-screen-location-cvrs-panel-remove-highlighted.png" alt="Tally screen with North Lincoln selected and the CVR export's trash icon highlighted" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-remove-cvr-file-modal.png" alt="VxAdmin Remove CVR File confirmation dialog" width="375"><figcaption></figcaption></figure></div>
