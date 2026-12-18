# Finalize the Election

{% hint style="info" %}
These steps must be completed by a system administrator.
{% endhint %}

Finalizing builds the election's ballots and election package and configures VxAdmin with the election. Finalize the election after you have proofed its ballots. Finalizing needs the translations, and the audio if your VxAdmin shows `Audio` in the side menu, for every ballot language.

## Finalize

* [ ] Select `Finalize` from the side menu
* [ ] Select `Finalize Election`
* [ ] Select `Finalize Election` to confirm

<div><figure><img src="../.gitbook/assets/vxadmin-election-definition-finalize-highlighted.png" alt="VxAdmin Finalize screen showing Election Not Finalized, with the Finalize Election button highlighted." width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-election-definition-finalize-confirm-modal-highlighted.png" alt="VxAdmin Finalize Election confirmation dialog saying the election can no longer be edited once finalized, with the Finalize Election button highlighted." width="375"><figcaption></figcaption></figure></div>

After you confirm, VxAdmin builds the ballots and the election package, which may take several minutes. Once it's done, the election can no longer be edited, and VxAdmin is configured with it.

If finalizing fails, VxAdmin shows the reason and the election can be edited again. See [VxAdmin Election Design Error Messages](vxadmin-election-design-error-messages.md "mention").

## Save the Ballots

* [ ] Insert a USB drive
* [ ] Select `Save Official Ballots`
* [ ] Select `Save`
* [ ] Select `Close`
* [ ] Select `Save Test Ballots`
* [ ] Select `Save`
* [ ] Select `Close`

<figure><img src="../.gitbook/assets/vxadmin-election-definition-finalized.png" alt="VxAdmin Finalize screen showing Election Finalized, with the Official Ballots and Test Ballots cards and their Save buttons." width="375"><figcaption></figcaption></figure>

VxAdmin saves the official and test ballots to the USB drive for printing.

The election is now finalized and VxAdmin is configured with it. Continue with [Save the Configuration Package](../vxadmin-system-setup/save-election-package.md "mention").
