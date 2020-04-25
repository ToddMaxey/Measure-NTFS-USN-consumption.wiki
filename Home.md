Welcome to the Measure-NTFS-USN-consumption wiki!

This script queries the NTFS USN journal to determine if you have a high USN consuption rate.

The default script settings are a 60 second sample with a threshold of 1,000,000 USN's and will log an event in the System event log with the results. If you do not exceed the threshold, the event will be Informational type, and if you exceed the threshold the event will be an Error type. The script also retains (in the registry) and reports the Journal ID of the volume(s) checked. If the Journal ID changes a System event log error will be logged.

This script should be suitable for monitoring DFSR and FRS volumes for NTFS Journal Wrap issues.