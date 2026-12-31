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
## Evidence excerpts

### Connections at collection

![Filtered connection output with no data rows](metasploitable-figure1-connections.png)

Figure 1 (p. 2) of the local Host Forensic Analysis report shows filtered TCP output with headers but no connection rows at collection time. The crop omits the listening-service list above it. It does not establish whether sessions were active earlier or show the process list.

### File search

![File search count of 59](metasploitable-figure4-file-count.png)

Figure 4 (p. 6) shows a count of 59 from a search for files modified in the preceding 120 minutes on one filesystem. It is not an inventory of every change since boot and does not establish malicious activity or authorship. The file list is omitted from this crop.

![Two file-list lines](metasploitable-figure4-file-list-excerpt.png)

Another crop from Figure 4 (p. 6) of the local report shows two timestamped listing lines for /etc/mtab and /etc/tomcat5.5/catalina.policy. The command and other entries are omitted. The excerpt does not establish the count, an exhaustive inventory, authorship or malicious activity.

### Service startup entries

![Timestamped smbd startup entry](metasploitable-figure3-smbd-start.png)

From Figure 3 (p. 5) of the local report, this crop shows one timestamped Samba startup entry. It does not establish log completeness, other service activity or an attack.

![DistCC startup entry](metasploitable-figure3-distccd-start-redacted.png)

Another crop from Figure 3 (p. 5) of the local report shows one timestamped DistCC daemon startup entry. The version and build details are masked. The excerpt does not establish log completeness, other service activity or an attack.

### Apache access log

![Redacted Apache log count](metasploitable-figure2-count-redacted.png)

Figure 2 (p. 4) shows a count of 108,099 lines matching an address pattern in the Apache access log; the pattern is masked. The command searched for the pattern anywhere in each line, so the count cannot reliably be attributed to one client or scanner. The individual requests are not shown.

![HTTP response fragment](metasploitable-figure2-404-user-agent.png)

Figure 2 (p. 4) of the local report shows a 404 status, response size of 294, and part of a Chrome-style user agent from one displayed record. The crop omits the request, timestamp, client, and marker. It does not show the other records or identify their source.

### Reported hashes

![Reported MD5 values for four logs](metasploitable-figure5-log-hashes.png)

Figure 5 (p. 7) of the local Host Forensic Analysis report shows MD5 values for four logs. This crop records the displayed values. It does not independently verify the logs or establish their provenance, the machine's power state, or clone integrity.

![Reported SHA-256 output](metasploitable-figure5-clone-sha256.png)

Another crop from Figure 5 (p. 7) shows the SHA-256 output that the report attributes to a disk-image clone. The file path is omitted, so the excerpt does not independently identify the file or verify it against the source. It does not establish the machine's power state.

### Authentication log

![Redacted authentication log record](metasploitable-figure3-auth-command-redacted.png)

Another crop from Figure 3 (p. 5) of the local report shows a timestamped sudo record for a Samba log-directory listing. The hostname, invoking account, terminal and working directory are masked. This entry records the displayed command; it does not establish the complete log history or prove an attack.




### Samba listing

![Redacted Samba log listing](metasploitable-figure3-samba-list-redacted.png)

Figure 3 (p. 4) of the local report shows three Samba listing rows: two zero-byte entries and one 811-byte entry. An IP portion of one filename is masked. The command and other entries are omitted. The excerpt shows only these displayed sizes, not a complete log inventory or absence of activity.

### Account entries

![Redacted account-list excerpt](metasploitable-figure4-account-tail-redacted.png)

Figure 4 (p. 6) of the local report shows the last three displayed /etc/passwd entries. The prompt is masked. This excerpt does not establish an account's creation, a complete account history, persistence or malicious activity.

The remaining findings above are not illustrated here yet. The local report and its embedded images remain the cited source; the report itself is not included.
