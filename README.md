# UWUR
Ultimate Windows Update Recovery Script
2026 by RoC-42

This script serves one purpose: fixing situations where Windows Update under Windows 11 x64 25H2 has become dysfunctional - and there is a good chance that this happens from time to time.
Over time I found that doing an Inplace-Upgrade is more efficient (~30 mins vs. >60mins for UWUR), but if one prefers not doing that, this script can help. 

The script starts with deleting VSS shadow copies of files, and all existing restore points, then creates one new restore point in case something goes wrong.
The script then processes a list of 10 steps, before each of which it will ask the user whether to proceed the next step, skip the next step, or cancel the script entirely. 

USE AT YOUR OWN RISK. 
UWUR operates deep under the hood of Win 11 and there is a chance of compromising your install up to the point where your machine wouldn't boot up anymore. 
I myself however did not experience any issues so far.
