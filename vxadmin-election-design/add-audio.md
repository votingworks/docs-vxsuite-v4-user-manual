# Add Audio

{% hint style="info" %}
These steps must be completed by a system administrator.
{% endhint %}

If your VxAdmin shows `Audio` in the side menu, the election needs a recorded audio clip of every election string in every ballot language, including English, before you can finalize it. You save the strings to a USB drive, have them recorded, and load the recordings back. Do this after you finish entering the election details and loading its translations.

## Save the Strings to Record

* [ ] Select `Audio` from the side menu
* [ ] Select the language
* [ ] Insert a USB drive
* [ ] Select `Save Audio Files`
* [ ] Select `Save`
* [ ] Select `Close`

<figure><img src="../.gitbook/assets/vxadmin-election-definition-audio-save-highlighted.png" alt="VxAdmin Audio screen with a language selected and no audio loaded, with the Save Audio Files button highlighted." width="375"><figcaption></figcaption></figure>

VxAdmin saves a ZIP file containing `manifest.csv`, which lists every string of the election in that language. Record each string as an MP3 file, named as in the manifest's `File` column, and add the files to the ZIP file without changing the manifest.

## Load the Audio Files

* [ ] Insert the USB drive containing the ZIP file
* [ ] Select the language
* [ ] Select `Load Audio Files`
* [ ] Select the file
* [ ] Select `Close`
* [ ] Confirm the language shows all of its strings loaded

<figure><img src="../.gitbook/assets/vxadmin-election-definition-audio-loaded-modal.png" alt="VxAdmin Audio Files Loaded dialog showing the number of audio files loaded." width="375"><figcaption></figcaption></figure>

Repeat both procedures for each ballot language. The election's audio is now loaded.

{% hint style="info" %}
If you change a string after loading its audio, save the audio files again, record the changed string, and load them again.
{% endhint %}
