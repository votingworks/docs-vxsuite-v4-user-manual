# Back Up and Restore

{% hint style="info" %}
These steps must be completed by a system administrator or an election manager.
{% endhint %}

VxAdmin can save a backup of its election data to a backup drive. A backup includes the election, all loaded cast vote records (CVRs) and ballot images, adjudications, and manual tallies. If a VxAdmin laptop fails or must be replaced, the backup can be restored onto an unconfigured VxAdmin so that work does not need to be repeated.

## Backup Drives

Backups are saved to a dedicated backup drive prepared by VotingWorks. Recommended drives and specifications are listed in the [Supply List](../miscellaneous/supply-list.md#backup-drives). Backup drives are formatted differently from the USB drives used for election packages, CVRs, and reports, and the two cannot be used interchangeably. A backup drive can be connected at the same time as a regular USB drive.

A backup drive holds one backup per election. Saving a new backup of the same election replaces the previous backup on the drive.

## Save a Backup

* [ ] Select `Election` from the side menu
* [ ] Select `Save Backup`
* [ ] If prompted, connect a backup drive
* [ ] Select `Save Backup` to begin

If no backup drive is connected, VxAdmin prompts you to connect one. After a backup drive is connected, VxAdmin shows the last backup of the current election saved on the drive, if there is one.

<div><figure><img src="../.gitbook/assets/vxadmin-save-backup-button.png" alt="Election screen with the Save Backup button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-save-backup-connect-backup-drive.png" alt="Connect Backup Drive dialog asking to connect a backup drive, with Cancel" width="375"><figcaption></figcaption></figure></div>

<figure><img src="../.gitbook/assets/vxadmin-save-backup-modal-highlighted.png" alt="Save Backup dialog showing Last Backup on Drive: None, with the Save Backup button highlighted" width="375"><figcaption></figcaption></figure>

While the backup is in progress, VxAdmin cannot be used for other tasks. You may lock the machine and the backup continues; its progress is shown again when the machine is unlocked. Select `Cancel Backup` to stop the backup and keep the previous backup on the drive.

When the backup is complete, VxAdmin shows the details of the saved backup.

* [ ] Select `Close`
* [ ] Disconnect the backup drive

<div><figure><img src="../.gitbook/assets/vxadmin-save-backup-in-progress.png" alt="Saving Backup dialog with a progress bar and Cancel Backup button" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-backup-saved.png" alt="Backup Saved dialog listing the saved election backup and a Close button" width="375"><figcaption></figcaption></figure></div>

{% hint style="info" %}
When to save a backup is up to your jurisdiction's policies. One common approach is to save a backup at the end of each day on which CVRs are loaded or ballots are adjudicated, since VxAdmin cannot be used for other work while a backup is running.
{% endhint %}

## Restore from a Backup

Restoring from a backup must be done by a system administrator. A backup can only be restored onto an unconfigured VxAdmin, and restoring requires restarting the machine in restore mode. A backup can be restored onto a different VxAdmin from the one that saved it, such as a replacement laptop, as long as it belongs to the same jurisdiction.

* [ ] Log in as a system administrator
* [ ] Select `Election` from the side menu
* [ ] Select `Restore from Backup...`
* [ ] Select `Restart in Restore Mode`

After you select `Restart in Restore Mode`, VxAdmin restarts in restore mode, which is marked by a banner at the top of every screen. Restore mode only allows restoring from a backup. To leave restore mode without restoring, select `Exit Restore Mode` and confirm by selecting `Restart`; VxAdmin restarts normally.

<div><figure><img src="../.gitbook/assets/vxadmin-restore-from-backup-button.png" alt="Unconfigured Election screen with the Restore from Backup button highlighted" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-enter-restore-mode-modal-highlighted.png" alt="Enter Restore Mode dialog with the Restart in Restore Mode button highlighted" width="375"><figcaption></figcaption></figure></div>

* [ ] Log in as a system administrator
* [ ] If prompted, connect the backup drive
* [ ] Select the backup you want to restore
* [ ] Select `Restore` to confirm

If no backup drive is connected, VxAdmin prompts you to connect one. After the backup drive is connected, VxAdmin lists the backups on it.

<figure><img src="../.gitbook/assets/vxadmin-restore-mode-connect-backup-drive.png" alt="VxAdmin in restore mode prompting to connect a backup drive" width="375"><figcaption></figcaption></figure>

<div><figure><img src="../.gitbook/assets/vxadmin-restore-mode-backup-list.png" alt="VxAdmin in restore mode listing the backups on the connected backup drive" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-restore-mode-confirm-modal-highlighted.png" alt="VxAdmin restore confirmation dialog for the selected backup, with the Restore button highlighted" width="375"><figcaption></figcaption></figure></div>

While the restore is in progress, VxAdmin shows its progress and cannot be used for other tasks. You can cancel the restore while it is in progress; VxAdmin is left unconfigured and the restore can be attempted again.

When the restore is complete, VxAdmin asks you to restart.

* [ ] Disconnect the backup drive
* [ ] Select `Restart`

VxAdmin restarts configured with the restored election. If a restore fails, VxAdmin is left unconfigured and the restore can be attempted again.

<div><figure><img src="../.gitbook/assets/vxadmin-restore-mode-in-progress.png" alt="VxAdmin in restore mode showing the restore in progress with a cancel button" width="375"><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/vxadmin-restore-mode-restore-complete.png" alt="VxAdmin in restore mode showing the restore complete with a Restart button" width="375"><figcaption></figcaption></figure></div>
