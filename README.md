# UWUR
Ultimate Windows Update Recovery Script
2026 by RoC-42 (GPL v3)

Credits to Manuel F. Gil und Shawn Brink whose work has been the foundation of my efforts.

This script serves one purpose: fixing situations where Windows Update under Windows 11 x64 25H2 has become dysfunctional - and there is a good chance that this happens from time to time.
The trigger for this project was the recent Windows Update Issue, where installation of KB5086672, KB5079473 would terminate (Installation Error 0x80070306).

After messing around for over 8 hours in total, I finally found that doing an Inplace-Upgrade is more efficient (~30 mins vs. >60mins for UWUR), but if one prefers not doing that, this script can help. 

Current version: 1.4.0.1 (Build 261224b). See CHANGELOG for details.

HOW TO USE
1. Save the script with the file extension .bat in a local, writable folder.
2. Start it and confirm the request for Admin Rights.
3. Answer each question with y (execute), n (skip) or x (exit), then press Enter.
4. Reboot your PC afterwards.

STEPS
1. Create a new restore point, optionally delete all older restore points and shadow copies
2. Stop the update services
3. Verify the WMI repository, optional salvage
4. Clear update-related registry flags and refresh group policy
5. Purge the update cache folders
6. Restore default permissions of the update services
7. Reset the NTFS transaction log
8. Restart the services
9. DISM repair and cleanup, optionally from a mounted Windows 11 ISO
10. SFC scan and CHKDSK at the next reboot
11. Check hosts file and connection, optional network stack reset if Microsoft Update is unreachable

Steps 1 and 7 can cause data loss, step 11 can delete manually set IP addresses. They show a warning and ask a second time.
Step 4 asks before it deletes the markers of a pending reboot. Restart your PC first if you have not done so.
Step 4 also removes update policies set by your company's IT.

LOGS AND BACKUPS
At startup the script creates the folder UWUR_backup next to itself. All files carry the time stamp of the run:
- UWUR_log_*.txt: log of the run
- registry_*.reg: registry keys before step 4. Double-click a file to restore it.
- older_shadow_copies_*.txt: IDs of the shadow copies that existed before step 1
- ipconfig_*.txt and network_*.txt: network configuration before the reset in step 11. If you use manually set IP addresses, enter them again from ipconfig_*.txt after the reboot. Do not run network_*.txt with netsh, it contains a reset command.
- service_permissions_*.txt: service permissions before step 6. To restore, run in an elevated Command Prompt: sc sdset SERVICE "CONTENT OF THE FILE"

USE AT YOUR OWN RISK. 
UWUR operates deep under the hood of Win 11 and there is a chance of compromising your install up to the point where your machine wouldn't boot up anymore. 
I myself however did not experience any issues so far.

FUNCTIONAL REMARKS
- Script requires Admin Rights.
- This script has in some respects been tailored to Win 11 x64 25H2. It may run on older versions as well, but there is a chance of missing some files and registry keys.
- Execution duration of the script depends on state of the Win 11 install. Usually, it should take around 20-40 mins.
- Step 10 schedules a chkdsk scan for the next reboot. Windows asks you to confirm it. The chkdsk scan can take up to 3h in extreme cases or on slow machines. 

CREDITS
- Shawn Brink
- Manuel F. Gil
- hunter1122 (GitHub)
- computerbase.de/forum/Sebbi
- computerbase.de/forum/BFF
- computerbase.de/forum/bezelbube
- computerbase.de/forum/PC295
