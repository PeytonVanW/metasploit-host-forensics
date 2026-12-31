# Forensic timeline

Dates and times below are those displayed in the report. A file’s modification time dates the file entry. An event time comes from a timestamp in a log excerpt. The embedded screenshots were available for review, but the underlying logs were not independently verified.

| Date or time | Evidence type | What the report supports | Source |
|---|---|---|---|
| May 14, 2012 | File modification time | At collection, the administrative shell-history link pointed to a null device and displayed this timestamp. The listing does not establish when the link was created or whether it remained in place continuously. | p. 6, Fig. 4 |
| Oct. 15, 2026 | File modification time | An empty, client-named Samba log displayed this date. It does not establish a scan or exploitation event that day. | pp. 3–4, Fig. 3 |
| Oct. 27, 2026 | File modification time and author account | An empty, Nmap-named Samba log displayed this date. The author dates an Nmap scan to Oct. 27. The filename and modification time alone cannot confirm the scan date. | pp. 3–4, Fig. 3 |
| Nov. 7 and Nov. 15, 2026 | Service-log events | The Samba excerpt records service starts on both dates. The DistCC excerpt also records a Nov. 15 startup. These entries establish what the services logged, without tying the starts to an exploit session. | p. 5, Fig. 3 |
| Nov. 15, 2026, 10:44:39–10:45:06 (UTC−05:00) | Timestamped web requests | Five selected Apache entries show requests with Nikto markers. All five received 404 responses. These timestamps place scanner-like activity within this interval. They do not establish the beginning, end, or total volume of the scan. | p. 4, Fig. 2 |
| Nov. 28, 2026, around 17:33 | Service-log events and file modification times | Samba and DistCC excerpts show service starts, and the displayed non-log files have 17:33 modification times. This is consistent with the author’s stated boot time. The separate count of 59 files used a rolling two-hour window, so it cannot be treated as a count starting exactly at boot. | pp. 5–6, Figs. 3–4 |
| Nov. 28, 17:41–17:46 | Timestamped examiner activity | The authentication excerpt records the examiner running commands to inspect logs. This places part of the live examination within that interval and shows that collection itself added log entries. The excerpt gives month and day without a year. | p. 5, Fig. 3 |
| Nov. 29, 2026 | Report date | This is the date on the cover. It does not establish when collection ended or when the disk image was made. | p. 1 |

**Events without a supported date.** The author reports that scanning preceded three successful service exploits in the earlier exercise and that exploitation predated the later boot. The report provides no timestamped session transcripts that place those exploits relative to the October file timestamps or the Nov. 15 web requests (pp. 3, 6). The author also describes a volatility-first collection sequence and says the virtual machine was powered off before imaging. The figures show collection, cloning, and hashing output, but they do not supply a complete timed acquisition record or independently establish power state (pp. 2–3, 7, Figs. 1 and 5).
