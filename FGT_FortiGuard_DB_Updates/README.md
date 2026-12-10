# Report on FortiGuard Database Versions and Update History for FortiGate Devices

A custom FortiAnalyzer (FAZ) report for monitoring FortiGuard database updates across FortiGate devices. It provides historical package versions, the latest observed version of each package per device, and an overview of successful update activity.

The report helps administrators compare database versions across their FortiGate deployment and identify devices that may require further investigation.

## Compatibility and prerequisites

- **FortiAnalyzer v7.6.x and v8.0.x** (ClickHouse).
- FortiGate devices must be sending **System Event Logs** to FortiAnalyzer.
- The target ADOM must support FortiGate reports (FortiGate or Fabric ADOM).
- Successful FortiGuard update events must be available as Analytics logs for the selected reporting period.

## Repository contents

| File / Directory | Description |
| --- | --- |
| [FortiGuard_Fleet_Update_and_Database_Status_Report.dat](./FortiGuard_Fleet_Update_and_Database_Status_Report.dat) | Native FortiAnalyzer report file, including the report layout, charts and datasets. |
| [Sample_Report.pdf](./Sample_Report.pdf) | Sample of the generated report. |
| [Datasets](./Datasets/) | Individual SQL dataset definitions for reference, testing and customization. |

## What the report includes

| Section | Description |
| --- | --- |
| **Executive Summary** | Number of reporting FortiGate devices, successful update events and distinct package identifiers observed. |
| **FortiGuard Database Update History** | Individual update events with timestamps, device names and package versions, grouped by application and threats, internet services and IoT, antivirus and malware, IPS and virtual patching, and certificates and security. |
| **Latest Observed FortiGuard Database Versions** | The most recent recorded version of each supported package per FortiGate, allowing versions to be compared across devices. |
| **FortiGuard Update Monitoring** | Daily update activity, update event counts by package, the last successful update per device, elapsed time since that event and the distribution of update servers. |

The datasets extract versions for 29 package identifiers, including Application Definitions (`appdb`), Proxy Application Definitions (`wapp`), Botnet Domain Database (`dnsbot`), URL Allow List (`uwdb`), Internet Service databases (`ffdb_mini`, `ffdb_std`, `ffdb_full`), IPS, antivirus and more.

## How the report works

FortiGate records successful updates as system event log ID `0100041000`. The report queries FortiGate Event logs using the following filter.

```sql
where $filter
  and subtype = 'system'
  and logid_to_int(logid) = 41000
```

Package identifiers and version strings are extracted from the log message (`msg`) using regular expressions. For example, `appdb(38.00356)` becomes the version `38.00356` in the corresponding package column.

The latest-version datasets select the most recent recorded version independently for each package and FortiGate serial number. The monitoring datasets aggregate successful events by device, date, package and update server.

A single event can contain multiple package versions, so the package counts can exceed the total number of successful events.

## Import the report into FortiAnalyzer

1. Open the [report DAT file](./FortiGuard_Fleet_Update_and_Database_Status_Report.dat) in GitHub and use **Download raw file** to save it locally.
2. Log in to FortiAnalyzer and select the ADOM containing the relevant FortiGate devices.
3. Navigate to **Reports > Report Definitions > All Reports**.
4. Open **More > Import**.
5. Browse to the downloaded `.dat` file and select the folder where the report should be saved.
6. Choose the conflict action appropriate for your environment. If matching report objects already exist, use **Overwrite** only when you intend to replace their definitions.
7. Click **OK** to import the report.

The native export includes its custom datasets and charts. The individual SQL files in the Datasets directory can be used to review or customize the queries.

## Generate the report

1. Locate **FortiGuard Fleet Update and Database Status Report** under **All Reports**.
2. Edit the report and configure the time period and FortiGate device selection in the **Settings** tab.
3. Save the settings, select the report and click **Run Report**.
4. Open the generated report to review the results.

View the [sample PDF report](./Sample_Report.pdf) for an example of the output.

## Interpreting the results

- **Latest observed version** is the most recent version recorded in the selected period. Different packages on the same device may have been recorded in different events.
- **Blank version cells** indicate that a matching package version was absent from the event or, in the latest-version tables, from the selected reporting period.
- **Recent** indicates that the last recorded successful update was less than 48 hours before the report ran.
- **Review** indicates that the last recorded successful update was at least 48 hours before the report ran. Investigate the gap in update activity and the availability of FortiGate logs.
- **Unknown** in the update-server chart indicates that the update server could not be extracted from the message.

Devices with no matching successful update events in the reporting period are absent from the results. The report reflects recorded log activity. Verify current installed package versions and update failures directly when additional investigation is needed.

## Troubleshooting

If the report is empty or incomplete:

1. In **Log View**, confirm that FortiGate system events with log ID `0100041000` are present.
2. Verify that the ADOM, selected devices and report time range include those events.
3. Ensure that the relevant logs are available for SQL reporting.
4. If necessary, open a dataset under **Reports > Report Definitions > Datasets** and test it against the same device and time range.

If the report import fails, verify the FortiAnalyzer version and target ADOM type.

## References

- [FortiAnalyzer 7.6 – Importing and exporting reports](https://docs.fortinet.com/document/fortianalyzer/7.6.6/administration-guide/490181/importing-and-exporting-reports)
- [FortiAnalyzer 8.0 – Importing and exporting reports](https://docs.fortinet.com/document/fortianalyzer/8.0.0/administration-guide/490181/importing-and-exporting-reports)
- [FortiOS Log Message Reference – 41000: LOG_ID_UPD_FGT_SUCC](https://docs.fortinet.com/document/fortigate/7.4.5/fortios-log-message-reference/41000/41000-log-id-upd-fgt-succ)
- [FortiGuard package identifiers and signature validation](https://community.fortinet.com/fortigate-3/technical-tip-validating-common-fortiguard-update-package-objects-signature-173390)
