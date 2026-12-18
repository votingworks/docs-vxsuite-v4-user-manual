# Configure VxAdmin

{% hint style="info" %}
These steps must be completed by a system administrator.
{% endhint %}

To configure VxAdmin for an election, load an election package provided by VotingWorks or downloaded from VxHub. The [full election package specifications](https://app.gitbook.com/s/Z4bC0rbmogHEUUuMLAUa/system-overview/election-package) can be found in the technical data package.

{% include "../.gitbook/includes/vxadmin-election-design.md" %}

## Load the Election Package

When VxAdmin is not configured, the screen prompts you to insert a USB drive containing an election package.

* [ ] Insert a USB drive containing the election package
* [ ] Select the file name of the correct election package

After the USB drive is inserted, VxAdmin automatically lists the election package(s) available on it.

<div><figure><img src="../.gitbook/assets/vxadmin-election-screen-unconfigured.png" alt="VxAdmin unconfigured Election screen prompting to insert a USB drive containing an election package." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-election-screen-select-election-package-highlighted.png" alt="VxAdmin Election screen listing an election package file on the USB drive, with the file highlighted." width="375"><figcaption></figcaption></figure></div>

Once configured, the election screen displays the title and date of your election as well as the date and time VxAdmin was configured.

<figure><img src="../.gitbook/assets/vxadmin-election-screen-configured.png" alt="VxAdmin Election screen showing the configured election with Save Configuration Package and Unconfigure Machine buttons." width="375"><figcaption></figcaption></figure>

If the election package is not listed:

* [ ] Select `Select Other File...`
* [ ] Select the file from the USB drive

## Remove the Election

If you need to change an election package or reset VxAdmin for the next election, you must unconfigure the machine.

* [ ] Select `Election` from the side menu
* [ ] Select `Unconfigure Machine`
* [ ] Select `Delete All Election Data` to confirm

<div><figure><img src="../.gitbook/assets/vxadmin-unconfigure-button.png" alt="VxAdmin Election screen as system administrator with the Unconfigure Machine button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-confirm-unconfigure-modal-highlighted.png" alt="VxAdmin Unconfigure Machine confirmation dialog, with the Delete All Election Data button highlighted." width="375"><figcaption></figcaption></figure></div>

After you select `Delete All Election Data`, VxAdmin returns to the initial `Election` screen. VxAdmin can be reconfigured by loading a new election package by repeating the steps above.
