# Timeline 
## Activity Timeline

| Sequence | Activity | Observation |
|---|---|---|
| 01 | Created Lab 03 directory structure | `evidence`, `logs`, `analysis`, and `reports` directories created |
| 02 | Queried Microsoft Defender status | Defender reported SxS Passive Mode |
| 03 | Reviewed Defender protection properties | Real-time protection and other listed features reported disabled |
| 04 | Identified registered antivirus products | Windows Defender and McAfee returned |
| 05 | Verified Sysmon service | Sysmon64 service was running |
| 06 | Inspected Sysmon configuration | Network and DNS monitoring enabled; image loading disabled |
| 07 | Reviewed Sysmon event filtering | Inclusion and exclusion rules observed across multiple event categories |
| 08 | Inspected Security event log metadata | Security log enabled with 2267 records |
| 09 | Queried authentication events | Displayed sample contained Event ID 4624 records |
| 10 | Reviewed authentication event details | SYSTEM account, Logon Type 5, and services.exe observed |
| 11 | Saved evidence files | Defender, antivirus registration, Sysmon configuration, and lab summary saved |

