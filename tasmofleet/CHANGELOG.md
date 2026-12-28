## 0.66.1 "Macquarie" (2026-12-28)

### Added

- **TasmoFleet can be installed in Home Assistant from the app repository github.com/hellwand/ha-apps (experimental).** The Home Assistant app is published: add `https://github.com/hellwand/ha-apps` in the app store of Home Assistant. Every release updates it. It is experimental and needs Supervisor 2026.10.4 or later (#444)

## 0.66.0 "Macquarie" (2026-12-21)

### Changed

- **A Home Assistant backup no longer stops the TasmoFleet app, so it does not interrupt a firmware update.** Home Assistant app: `backup: hot`. The Supervisor calls `tasmofleet db snapshot` before it packs the app's data, and the first start after a restore uses that consistent copy of the database (#444)
- **An edge image shows the version it leads to, for example 0.66.0-edge, instead of the last release.** An `edge` build calls itself `0.66.0-edge (<commit>)` instead of `0.65.0+edge (<commit>)`: it holds the changes of the next release, not the last one (#1787)

### Security

- **The Home Assistant app has its own AppArmor profile and can write only to its own data folder.** Home Assistant app: an AppArmor profile (`apparmor.txt`) limits the app to its own programs, its data folder and the network (#444)
- **Inside Home Assistant, TasmoFleet now checks the Supervisor's version and lets nobody in through the sidebar until it is 2026.10.4 or later.** Home Assistant app: the ingress listener asks the Supervisor for its version and answers every user with a page that says what to do while it is older than 2026.10.4 or does not answer. An older Supervisor forwards group headers a client made up, so a user could claim to be an administrator (#444)

## 0.65.0 "Kõpu" (2026-12-21)

### Added

- **A restore over MQTT also writes the device's files over MQTT when its Tasmota was built with USE_UFILESYS_MQTT, so a device without a reachable web page gets its files back too.** A restore over MQTT writes the files of the backup with `FileUpload` Type 8 when the firmware was built with `USE_UFILESYS_MQTT` and no SD card is mounted; stock firmware gets them over HTTP as before. The confirmation page and the result name the way. A restore over MQTT also no longer waits for a timeout when the device's HTTP is already known to fail (#1066)
- **You can put a newer decode-config into TasmoFleet's data folder, so backups of a new Tasmota version can be read without waiting for a TasmoFleet release.** An executable `decode-config` in the data folder is used instead of the built-in one after a restart. The About page and the start log name the decoder in use, and say why a file cannot be used or that the built-in one is newer; see "Your own backup decoder" in the installation guide (#1777)

### Changed

- **The policy page shows a setting changed elsewhere at once, also on devices with SetOption4 1.** The policy live view also takes the replies of devices with `SetOption4 1`, which answer on `stat/<topic>/<COMMAND>`: a setting changed from a console or another tool shows up at once instead of at the next periodic read (#781)
- **Backups of devices on Tasmota 16.1.0 are decoded.** The bundled decode-config is 16.1.0, on Raspberry Pi images too, where it now is the ARM build that decode-config publishes itself. A backup decoded by the new version names some settings differently, so comparing it with an older copy can show rows that no one changed; the check after a restore reads both with the new version (#1774)

## 0.64.0 "Ar-Men" (2026-12-21)

### Added

- **The Settings tab of an offline device shows its last known settings from the newest backup.** Read-only, with the backup's date and age: broker, port, user, client, topics, encryption, host name, fixed address and Wi-Fi network, so a wrong broker address can be found while the device does not answer. The same view opens for a device in safeboot or on minimal firmware (#1614). Without a readable backup it shows what was last read from the device (#1201, thanks @Noschvie)
- **The settings of two devices can be compared, also when one of them is offline.** Tick two devices in the list and choose "Compare settings", or start from a device's Backups tab. The page compares the newest decoded backup of each device and shows only what differs. Names, addresses and counters, which always differ, are hidden until you ask for them; secrets are never shown (#1202, thanks @Noschvie)

### Changed

- **An available firmware update no longer turns a location to Warning, and its tile says what is wrong.** The tile names each reason, for example "2 differ from policy · 5 updates available", and opens the device list filtered to the devices it counts. The list shows the reasons as badges, now also "Off location" and "Backup failed". `tasmofleet_status`, `tasmofleet_location_status` and `tasmofleet_location_devices` follow the same rule (#1768, thanks @Noschvie)

## 0.63.0 "Neist Point" (2026-12-21)

### Upgrade notes

- The database gets a new table for the finished policy checks (migration 0060); existing data is not changed and there is nothing to do (#1715)

### Added

- **With more than one location, the dashboard shows the status of each.** A tile per location says OK, Warning, Critical or Unknown and counts why, and opens the device list of that location. Critical means that a production device has been offline for 5 minutes or longer; an update or a restore that TasmoFleet runs has 15 minutes. Warnings are values that differ from the location or the policy, a newer firmware release (not for devices excluded from updates), a failed backup, stale values and a refused login. Development and lab devices are counted but never change the status (#1343, thanks @Noschvie)
- **The status of the fleet and of each location is on /metrics.** `tasmofleet_status` is the worst status of the locations. With "Device names in the metrics" on, `tasmofleet_location_status` and `tasmofleet_location_devices` say it per location, by the same rules as the dashboard ([docs/metrics.md](https://github.com/hellwand/tasmofleet/blob/main/docs/metrics.md)) (#1624, thanks @Noschvie)

### Changed

- **Run now and Check now on the Policy pages work in the background: the page answers at once, shows how far the check is, and Cancel ends it.** The check no longer depends on the browser: closing the tab or a reverse proxy's timeout does not cut it short, and a second click joins the check that is running. A finished check is listed in Activity with who started it, how long it took, how many devices were read or did not answer, and how many deviate (#1715, thanks @Noschvie)

### Fixed

- **Two relays of one device can be switched one right after the other; the answer for the first no longer frees the switch of the second too early.** The answer for one relay no longer replaces the switch of another relay whose command is still on its way, in the device list and on the device page. The switch was enabled too early, and pressing it again turned that relay back (#1749)
- **Use device name is no longer refused because TasmoFleet saved a reading in the same moment.** The answer was "The device changed meanwhile" although nobody had edited the device. A name changed meanwhile is still refused, and no other edit is lost (#1766)

## 0.62.0 "Lange Jaap" (2026-12-21)

### Upgrade notes

- **Every location gets an empty set of expected values.** Migration 0059 adds the column `expected` to `locations`; no other data is changed (#1342)

### Added

- **A location can say what its devices should have, and the device page shows what differs.** Devices, Locations, Edit: broker host, IP ranges, group topics, time zone, time servers, coordinates and firmware address, each optional. The device page compares them with what the device reported or its newest backup holds. Nothing is sent to a device. Where a location names its broker, this replaces "Differs from broker host". Edit also replaces Rename (#1342, thanks @Noschvie)
- **A guide for devices on a second MQTT broker, linked from the MQTT settings.** [Devices on a second broker](https://github.com/hellwand/tasmofleet/blob/main/docs/mqtt-bridge.md) shows how to bridge a remote Mosquitto broker to the one TasmoFleet uses: the connection block, TLS, the rights of the bridge's login, how to check it and what does not work over a bridge (#1349)
- **Failed backup attempts can be deleted, and a newer backup clears them from the list.** Device, Backups: a failed attempt has Delete in its menu and a checkbox for Delete selected (admins). A successful backup removes the failed attempts before it, and so does Prune now. The audit log keeps every failure (#1717, thanks @Noschvie)
- **The device list can be grouped by location.** Devices, List: "Group by: Location" in the filter bar puts each location in its own block under a heading that counts its devices and the offline ones; a heading folds its block away. Offered when there is more than one location (#1732, thanks @Noschvie)

### Fixed

- **The result of a scheduled backup run no longer covers the next column in Activity.** The Result column of the Activity history is wide enough for "Completed with warnings". Scheduled backup runs also have an ID of their own there, for example RUN-0012 instead of "Run", and their page shows it (#1725, thanks @Noschvie)
- **A power switch can no longer be pressed twice by accident while the device is still answering.** A live update of the device list or the device page no longer replaces a power switch whose toggle is still on its way: the fresh switch could be pressed again and turned the relay back (#1730)
- **The device page no longer jumps while you read it.** When a device reported new values, its page scrolled by itself, by about 150 px on a phone, once it was scrolled past the header. A tap at that moment could hit another control (#1744)

## 0.61.0 "Fanad Head" (2026-12-20)

### Upgrade notes

- **Every device is placed in the new location Home base.** Migration 0058 adds the table `locations` with that one location and the column `location_id` to `devices`; no other data is changed (#1341, thanks @Noschvie)

### Added

- **Manage the places your devices are in on the new Locations page.** The new Locations page (Devices, Locations, for admins) lists every location with its device count and lets you add, rename and delete locations. The default location, Home base, can be renamed but not deleted, and a location can be deleted only while no device is in it; the page says why and links to its devices (#1341, thanks @Noschvie)
- **See and filter devices by location.** As soon as a second location exists, the device list and Device backups have a Location filter (`?location=`), the device page names the location and links to its devices, and the Edit page has a Location field. The device list also has a Location column, off until it is chosen in Columns; it sorts by name and each entry narrows the list to that place. With one location only the Columns entry is new (#1341, thanks @Noschvie)
- **Edit tags and environment on several devices at once.** The bulk bar of the device list has a new action, Edit…, for admins. It adds and removes tags and sets the environment on the selected devices, shows every device before and after in a preview, and saves them one by one: a device that would have more than 32 tags is refused on its own, and the result lists who was saved, unchanged, refused, changed meanwhile or deleted. It changes only what TasmoFleet stores and sends nothing to the devices, so offline devices are edited too. The bar's note now reads "2 offline: device actions skip them" (#1621, thanks @Noschvie)
- **Move several devices to another location at once.** As soon as a second location exists, the bulk Edit dialog also has the field Move to location. The preview shows every device's location before and after, and each moved device gets one entry in the audit log with both names. Nothing is sent to the devices (#1341, thanks @Noschvie)

## 0.60.0 "Westerheversand" (2026-12-11)

### Upgrade notes

- Migration 0057 adds the column `environment` to `devices` (production, development or lab). Every existing device becomes production; no other data changes (#1335)

### Added

- **Each device can be marked as production, development or lab.** The Edit page has an Environment select after Tags. Every device starts as production, existing ones included; a network scan, the MQTT discovery or an import never changes the mark, and every change is in the audit log as an edit of the environment (#1335, thanks @Noschvie)
- **The device list, its filter and the device page show each device's environment.** The device list has an Environment column after Status, on by default (PROD stands out, DEV and LAB are muted); the phone cards and the device page header show the same tag next to the status. The filter bar of the device list and of Device backups has an Environment select that combines with the other filters, for example Lab and Offline. A column layout you saved earlier shows the new column at the end of its unpinned columns; hide it in Columns if you do not want it (#1335, thanks @Noschvie)
- **The dashboard's Offline tile says how many of the offline devices are production.** The tile keeps its number and its link. While at least one offline device is marked development or lab, its hint reads, for example, "3 production · 9 development or lab" instead of "not reachable"; the two numbers add up to the tile's value. Development and lab devices still count in the Offline tile and in Needs attention; a later release lets only production devices degrade the status, see #1343 (#1335, thanks @Noschvie)
- **The device page shows the MQTT host a device really uses, and flags it when it is not TasmoFleet's broker.** The Identity card has an MQTT host row (`host:port`, port 0 shown as 1883) and a neutral "Differs from broker host" badge when that host shares no name or address with the broker host configured in TasmoFleet; ports 1883 and 8883 of one broker count as the same broker. The badge compares with the configured broker host only, not with the aliases heard on the broker (#597), and it stays off while MQTT is off. Known limit: every device is flagged when the broker host configured in TasmoFleet shares no address with the host the devices use, for example a loopback address for a broker on the same machine, or a container or add-on service name (#1330, thanks @Noschvie)
- **The device list has an optional Tags column.** Show it in Columns, like OTA URL and Group topic. Each tag is a link that narrows the list to the devices with that tag, as the Tag select does, and keeps your search, the other filters and the sort; the column sorts by the tags as they are listed. Setting tags on several devices at once follows in 0.61.0, see #1621 (#1006, thanks @Noschvie)

## 0.59.1 "Lindesnes" (2026-12-11)

### Changed

- **Text is larger on phones, and lines have more room at every width.** On screens narrower than 45rem, body text, controls and card headings are 17 px (Apple's Body size), secondary lines 15 px, hints 13 px and badges 12 px, and the titles grow with them; desktop keeps its text sizes. Text has a line height of 1.5 and headings and titles 1.3 at every width (WCAG 1.4.8), so desktop pages are a few pixels taller; the compact device header keeps 1.25 and the number in a stat tile 1.2. This visible change ships in a patch release on purpose, as the last part of the 0.59 accessibility work (#1271)

### Fixed

- **A new installation whose container sets the device networks now leads its first admin to the setup and starts in Simple mode.** An installation with no finished setup and no device is new, however its device networks are set: the dashboard sends an admin who signs in by trusted header, OIDC, a local account or Home Assistant ingress to the setup, and finishing the setup stores Simple mode (a mode fixed by the container still wins). Before, `TASMOFLEET_DEVICE_NETWORKS` made the dashboard skip the setup, which stayed reachable only by its address or the first-start link. An installation that already holds devices keeps its mode: it is not sent into the setup, and finishing the setup by its address no longer changes the mode. The setup page no longer ticks the network scan when the field holds a range wider than one scan covers, and says when the field shows the stored value instead of a suggestion (#1693)

## 0.59.0 "Lindesnes" (2026-12-11)

### Changed

- **Text, links and status colours meet the enhanced 7:1 contrast, and the focus ring inside menus, segmented controls and text fields is 3 px wide.** In the light and the dark theme, secondary text, links, the primary and the destructive button, the ok, warning, danger and neutral text colours, the console hint and the dim terminal text are raised from the AA contrast to 7:1 (WCAG 1.4.6). A focus ring drawn inside a clipping container is 3 px wide (WCAG 2.4.13); rings outside the control stay 2 px (#1269)
- **Small controls are easier to hit and buttons sit further apart.** The info button, "Reset to default", the select boxes of the tables (select-all included), the Copy buttons, the device header's update button, the crumb links, the table links, the setting switches, the toast's close button, the sign-in brand link and a linked badge are at least 28 px targets with a mouse and 44 px on a phone; the console's folded reply is a 44 px target on a phone. Buttons side by side are 12 px apart (#1270, #1391)

### Fixed

- **A Power command sent right after a Backlog that switched the same relay is no longer answered by the Backlog's echo.** Over MQTT, a default Tasmota follows the reply of a Power part with a plain `stat/<topic>/POWER2` echo. After a Backlog whose parts had all answered (for example `Backlog TelePeriod 60; Power2 ON`, then `Power2 OFF`), that echo could answer the next Power command and show the relay in the wrong state. The device's topic is now held 600 ms after the last reply of a Backlog with a Power part (10 s at most) and the echo is dropped; a Backlog without a Power part gives the topic back at once. A `Delay` longer than 10 s inside a Backlog stays a known limit (#1696)
- **A restart announced on a topic that another device also uses no longer writes that device's boot count and restart reason.** Such an INFO3 still counts as one restart, but a foreign restart can no longer add a step to the restart history or make a crash look deliberate (#1692)
- **Restore reads the group topics of a device stored by hostname.** After a restore, the group topics of such a device are read and stored before the verifying backup, instead of being refused as a changed device and left to the background reader (#1700)
- **The audit log names a changed setting by a noun.** A summary no longer reads "Changed setting: Keep audit entries for" or "Send when and 2 more": nine settings whose form label starts a sentence (the firmware, HTTP check, settings reread and device report intervals, the audit entry age limit, the update notice filter, the e-mail recipients, the settings memory warning level and the minimum backup age) are listed under a noun; the settings page keeps its labels (#1698)
- CI: a flaky e2e test of the device list's sideways scroll is fixed; the table itself kept its scroll across live refreshes (#1656)

