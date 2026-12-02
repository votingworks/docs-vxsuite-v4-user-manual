# VxMark Maintenance Manual

For reference information on VxMark, see the following links:

* **Hardware Overview -** [VxMark Hardware](https://app.gitbook.com/s/Z4bC0rbmogHEUUuMLAUa/system-overview/vxmark-hardware "mention")
* **Software Functionality -** [VxMark Function](https://app.gitbook.com/s/Z4bC0rbmogHEUUuMLAUa/system-overview/vxmark-function "mention")

## Hardware Maintenance

Review the warnings and cautions listed below first. Then below that, find specific recommendations about other maintenance.

### Warnings

1. **Never** try to perform complex repairs on VxMark.
2. The bottom panel is sealed. Do **not** remove the seals. Only VotingWorks should perform repairs that require removing panels.
3. The VxMark HP4001dn printer performs best when stored at room temperature.  If the HP4001dn printer or its toner is ever stored in hot conditions above 100 °F for more than 4 hours, replace the toner for optimal function. If the HP4001dn printer is ever stored in cold conditions below 60 °F, avoid suddenly bringing it up to warmer temperatures and using it, and instead let it sit at room temperature as long as possible before printing with it.

{% hint style="info" %}
If the HP4001dn printer must ever be operated at cold temperatures below 60 °F for more than an hour, then to preserve print quality you must configure the printer settings as follows using the menu buttons in the front of the printer:

`Main Menu` > `Setup` > `Tray Management` > `Default Paper Type` > `Mid-Weight 96-110g`

Don't change any other printer menu settings. You can return this setting to the default when using the printer again at typical warmer temperatures.
{% endhint %}

### VxMark Cleaning

VotingWorks recommends cleaning the screen, accessible controller, and USB port as needed. Clean the screen and controller by gently wiping them with cleaning wipes, such as ULINE S-12236 or equivalent. Clean the USB port by blowing it out with air in a can, such as ULINE S-6771 or equivalent, from a distance of at least one foot. Read all manufacturer safety instructions before using air in a can.

### VxMark Printer Maintenance <a href="#vxmark-printer-maintenance" id="vxmark-printer-maintenance"></a>

VxMark uses a HP LaserJet Pro 4001dn printer to print ballots. The [manufacturer specifications](https://github.com/votingworks/docs-vxsuite-v4/blob/main/hardware-assets/cots-documentation/central-system/hp-laserjet-pro-4001dn/hp-laserjet-pro-4001dn-datasheet.pdf) and [manufacturer user guide](https://github.com/votingworks/docs-vxsuite-v4/blob/main/hardware-assets/cots-documentation/central-system/hp-laserjet-pro-4001dn/hp-laserjet-pro-4001dn-user-guide.pdf) are included in the documentation repository. For more troubleshooting tips on the printer, consult the [HP Printer FAQs](../miscellaneous/hp-printer-faqs.md "mention") section.

#### Paper Specifications <a href="#paper-specifications" id="paper-specifications"></a>

VotingWorks recommends using only the printer's Tray 2, which is the bottom, higher capacity tray. When using this printer with VxMark, paper should be between 28 lb and 32 lb bond weight, to account for both printer [manufacturer specifications](https://github.com/votingworks/docs-vxsuite-v4/blob/main/hardware-assets/cots-documentation/central-system/hp-laserjet-pro-4001dn/hp-laserjet-pro-4001dn-datasheet.pdf) and to ensure printed ballots are scannable by VxScan. Using paper outside of the manufacturer specified weight range may result in jams and incorrect operation. All paper should be letter-sized.

#### Toner Specifications <a href="#toner-specifications" id="toner-specifications"></a>

The HP LaserJet Pro 4001dn requires genuine HP toner cartridges. Both the HP 148A Black Original LaserJet Toner Cartridge and the HP 148X High Yield Black Original LaserJet Toner Cartridge are acceptable.

The printer comes with toner installed. When replacing the toner, refer to the [manufacturer's instructions](https://support.hp.com/us-en/document/ish_5455373-5578919-16).

## Software Maintenance

There are no required steps for maintaining the software or firmware. The software is installed by VotingWorks and cannot be modified. The underlying databases for all applications are self-maintaining, so you don't need to tune them.

## Data Maintenance

VxMark does not store voter selections or tabulate ballots. It stores only the election package it was configured with, its settings and printed ballot count, the polls state, the results of diagnostic tests, and the logs. These take little space, so as long as you stay within the specified [System Limits](https://app.gitbook.com/s/Z4bC0rbmogHEUUuMLAUa/system-performance-and-specifications/system-limits "mention"), VxMark shouldn't run out of disk space. System administrators and election managers can see the free disk space available on VxMark by selecting `Diagnostics` from their menu.

When you unconfigure the machine, the election data is removed and the disk space is recovered.

There is no need to perform data backups. The only files to retain after an election are the logs, which an election manager or system administrator saves to a USB drive. See [Retaining and Removing Files - VxMark](../vxmark/retaining-and-removing-files.md "mention") for details.

## Troubleshooting

To diagnose a problem, an election manager or system administrator can check the status of the printer, accessible controller, and other hardware, and test each one, from the diagnostics interface. Save a readiness report as a record of the results. For instructions, see [VxMark Diagnostics](../vxmark/diagnostics.md "mention"). For what to do about a message VxMark shows on screen, see [VxMark Error Messages](../vxmark/vxmark-error-messages.md "mention").

* **Software problems:** If VxMark shows an error or stops responding, restart the machine. If the problem persists, an election manager can unconfigure VxMark and configure it again from the election package (see [Configure VxMark](../vxmark/configure-vxmark.md "mention")). If the problem still persists, save the logs and contact VotingWorks support.
* **Printer problems:** For paper jams, print quality, and other printer issues, see [HP Printer FAQs](../miscellaneous/hp-printer-faqs.md "mention").
* **Failed printer:** A poll worker or election official can replace a failed printer with the printer from a spare VxMark.
* **Other failed equipment:** Replace VxMark with a backup unit or contact VotingWorks for a replacement unit, as described in [Maintenance Overview](maintenance-overview.md "mention"). To bring a backup unit into service, configure it as described in [Configure VxMark](../vxmark/configure-vxmark.md "mention") and open polls as described in [Open and Close Polls](../vxmark/open-and-close-polls.md "mention").
* **Software upgrades:** Only VotingWorks upgrades the VxMark software. VxMark does not check the software version of the VxAdmin that saved its election package, so there is no version-matching step.

## Maintenance Support & Spare Recommendations

VotingWorks recommends having extra paper at every voting location. If the printer runs out of paper, VxMark doesn't let voting sessions start or continue until paper is reloaded.

VotingWorks recommends having an extra toner cartridge easily available. VxMark warns when toner is low. Extra toner cartridges don't need to be at every voting location, but should be transportable to voting locations within a reasonable time window.

Maintenance tasks can be performed by election managers or system administrators where VxMark is used or stored. Repairs that require removing panels must be performed by VotingWorks.

