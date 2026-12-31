# Host Forensic Analysis of Metasploitable2

I examined a Metasploitable2 Linux host after an authorized classroom security exercise. I performed both the test and the live-host examination. This case study covers what I could establish from the host after the exercise and where the evidence ends.

## Reported activity

In the earlier exercise, I reported obtaining root shells through vsftpd and Samba and a service-account shell through DistCC. The forensic report contains no session transcripts or privilege output from those events. The shell outcomes come from my account of the exercise (p. 3).

## Host findings

- **Connections and processes.** At collection time, the filtered network display showed no established connections. The process excerpt showed only the end of the listing. Neither establishes which sessions were active during the earlier exercise (pp. 2–3, Fig. 1).
- **Web scanning.** Five selected Apache entries contained Nikto markers and a Chrome-style user agent. All five requests received 404 responses. A separate search counted 108,099 lines matching an address pattern anywhere in the log. That count cannot reliably be attributed to one client or scanner (pp. 3–4, Fig. 2).
- **Service and authentication logs.** Two client-specific Samba logs were empty. The displayed Samba and DistCC excerpts showed service startup. The authentication excerpt recorded my own collection commands, demonstrating that the examination changed the live log (pp. 4–5, Fig. 3).
- **File changes and accounts.** A search found 59 files modified within a rolling two-hour window on one filesystem. The report shows a partial file listing and the last three account entries. That scope was too narrow to determine whether an account had been added or persistence remained (p. 6, Fig. 4).

## Evidence quality

The report shows MD5 values for four live logs and a SHA-256 value for a disk-image clone. I recorded that the virtual machine was powered off before cloning. The hashing output documents the displayed values but does not establish the machine’s power state or verify the clone against its source (p. 7, Fig. 5).

The review was limited to the report and its embedded screenshots. The original logs and disk image were unavailable for an independent check, and the collection lacked a complete timed record and chain-of-custody documentation. The clearest finding is that the web server recorded scanning activity. The available excerpts leave the earlier shell sessions and their lasting effects unresolved.

The source report is retained locally and is not included in this repository.
## Supporting notes

- [Methodology](docs/methodology.md)
- [Forensic timeline](docs/timeline.md)
## Evidence excerpt

![Filtered connection output with no data rows](metasploitable-figure1-connections.png)

This crop is from Figure 1 on page 2 of the local Host Forensic Analysis report. The filtered TCP output shows headers but no connection rows at collection time. The crop omits the listening-service list above it. It does not establish whether sessions were active earlier, and it does not show the process list.

![File search count of 59](metasploitable-figure4-file-count.png)

This excerpt from Figure 4 on page 6 shows a count of 59 from a search for files modified in the preceding 120 minutes on one filesystem. It is not an inventory of every change since boot and does not establish malicious activity or authorship. The file list is not included in this crop.

![Timestamped smbd startup entry](metasploitable-figure3-smbd-start.png)

This crop is from Figure 3 on page 5 of the local Host Forensic Analysis report. It shows one timestamped Samba startup entry; it does not establish log completeness, other service activity, or an attack.

![Redacted Apache log count](metasploitable-figure2-count-redacted.png)

This crop is from Figure 2 on page 4 of the local Host Forensic Analysis report. It shows a count of 108,099 lines matching an address pattern in the Apache access log; the pattern is masked here. The command searched for the pattern anywhere in each line, so the count cannot reliably be attributed to one client or scanner. It does not show the individual requests.

The remaining findings above are not illustrated here yet. The local report and its embedded images remain the cited source; the report itself is not included.
