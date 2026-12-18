# VxAdmin Election Design Error Messages

These are the error messages VxAdmin shows while you create an election on it. For other VxAdmin error messages, see [VxAdmin Error Messages](../vxadmin-system-setup/vxadmin-error-messages.md "mention").

| Error Message | Election Official Action | Log File Entry |
| --- | --- | --- |
| **Creating an election** | | |
| Unable to Create Election - The file must be on the USB drive. | Select the election definition file or election package from the USB drive. | <p>eventId: election-definition-created<br>disposition: failure</p> |
| <p>Unable to Create Election - Invalid election package zip file.<br>Unable to Create Election - Invalid election definition file.<br>Unable to Create Election - Invalid system settings file.<br>Unable to Create Election - Invalid metadata file.</p> | Check that you're selecting a valid election definition file or election package. | <p>eventId: election-definition-created<br>disposition: failure</p> |
| **Loading translations** | | |
| Failed to Load Translations - The file must be on the USB drive. | Select the translations file from the USB drive. | <p>eventId: translations-file-loaded<br>disposition: failure</p> |
| <p>Failed to Load Translations - The file could not be read.<br>Failed to Load Translations - The file is too large.<br>Failed to Load Translations - The file is not a valid CSV file.<br>Failed to Load Translations - The file has no entries.</p> | Check that you're selecting the translations file VxAdmin saved, with the translations filled in. | <p>eventId: translations-file-loaded<br>disposition: failure</p> |
| Failed to Load Translations - The file is missing required columns: \<columns> | Add back the listed columns, as they were in the file VxAdmin saved, and load the file again. | <p>eventId: translations-file-loaded<br>disposition: failure</p> |
| Failed to Load Translations - The file has more than one row with the ID: \<id> | Remove the duplicate row and load the file again. | <p>eventId: translations-file-loaded<br>disposition: failure</p> |
| **Loading audio files** | | |
| Failed to Load Audio Files - The file must be on the USB drive. | Select the ZIP file from the USB drive. | <p>eventId: audio-files-loaded<br>disposition: failure</p> |
| <p>Failed to Load Audio Files - The file could not be read.<br>Failed to Load Audio Files - The file is too large.<br>Failed to Load Audio Files - The file is not a valid zip file.<br>Failed to Load Audio Files - The file does not contain manifest.csv.<br>Failed to Load Audio Files - The manifest is not a valid CSV file.<br>Failed to Load Audio Files - The manifest has no entries.<br>Failed to Load Audio Files - The manifest is missing required columns: \<columns></p> | Check that you're selecting the ZIP file VxAdmin saved, with its `manifest.csv` unchanged. | <p>eventId: audio-files-loaded<br>disposition: failure</p> |
| Failed to Load Audio Files - The manifest has more than one row with the same IDs. Remove the duplicate rows. | Remove the duplicate rows from `manifest.csv` and load the file again. | <p>eventId: audio-files-loaded<br>disposition: failure</p> |
| <p>Failed to Load Audio Files - The following IDs in the manifest were not found in the election definition. They may have been removed. Save a new copy of the audio files to get the latest set of IDs.<br>Failed to Load Audio Files - The Text column in the manifest is outdated for some rows. Save a new copy of the audio files to get the latest text.</p> | Save the audio files again, record the strings whose text changed, and load the new ZIP file. | <p>eventId: audio-files-loaded<br>disposition: failure</p> |
| Failed to Load Audio Files - The following audio files are not valid MP3 files. | Replace the listed files with MP3 recordings and load the file again. | <p>eventId: audio-files-loaded<br>disposition: failure</p> |
| Failed to Load Audio Files - There are extra files that are not listed in the manifest. Remove them and try again. | Remove the listed files from the ZIP file and load it again. | <p>eventId: audio-files-loaded<br>disposition: failure</p> |
| **Proofing ballots** | | |
| Missing translations for \<language>. | Load the translations for that language. See [Translate the Election](translate-the-election.md "mention"). | <p>eventId: election-definition-ballot-proof-viewed<br>disposition: failure</p> |
| **Finalizing the election** | | |
| Finalizing Failed - An unexpected error occurred. Finalize the election again to retry. | Check that the translations, and the audio if your VxAdmin shows `Audio`, are loaded for every ballot language, then finalize the election again. If it fails again, contact VotingWorks support. | <p>eventId: election-definition-election-package-built<br>disposition: failure</p> |
| Finalizing Failed - VxAdmin restarted before finalizing finished. Finalize the election again to retry. | Finalize the election again. | <p>eventId: election-definition-election-package-built<br>disposition: failure</p> |
