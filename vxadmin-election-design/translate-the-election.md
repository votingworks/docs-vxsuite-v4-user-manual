# Translate the Election

{% hint style="info" %}
These steps must be completed by a system administrator.
{% endhint %}

If the election has ballot languages other than English, load a translation of every election string for each of those languages. You save the strings to a USB drive as a file, have the file translated, and load it back. Do this after you finish entering the election details.

## Save the Strings to Translate

* [ ] Select `Translations` from the side menu
* [ ] Select the language
* [ ] Insert a USB drive
* [ ] Select `Save Translations`
* [ ] Select `Save`
* [ ] Select `Close`

<figure><img src="../.gitbook/assets/vxadmin-election-definition-translations-save-highlighted.png" alt="VxAdmin Translations screen with a language selected and no translations loaded, with the Save Translations button highlighted." width="375"><figcaption></figcaption></figure>

VxAdmin saves a CSV file listing every string of the election in that language. Fill in the `Translation` column for each string, leaving the other columns as they are.

## Load the Translations

* [ ] Insert the USB drive containing the translated file
* [ ] Select the language
* [ ] Select `Load Translations`
* [ ] Select the file
* [ ] Select `Close`
* [ ] Confirm the language shows all of its strings loaded

<figure><img src="../.gitbook/assets/vxadmin-election-definition-translations-loaded-modal.png" alt="VxAdmin Translations Loaded dialog showing the number of translations loaded." width="375"><figcaption></figcaption></figure>

Repeat both procedures for each ballot language other than English. The election's translations are now loaded.

{% hint style="info" %}
Ballot previews and finalizing need a translation of every string. If you change a string after loading its translation, translate it and load it again.
{% endhint %}
