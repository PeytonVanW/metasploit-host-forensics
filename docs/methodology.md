## Methodology

I examined a live Linux lab host after an authorized security exercise. I had also performed the earlier test. The examination used host records to assess what traces remained. The reported access during the exercise comes from my account on page 3. The report contains no session transcripts that independently confirm it (pp. 2–3, 7).

1. **Capture volatile state.** I reported checking network connections and running processes first, following the order-of-volatility guidance in RFC 3227. The filtered connection display showed no established connections at collection time. The process image showed only the end of the listing. These snapshots describe a later observation and cannot establish which sessions were active during the exercise (pp. 2–3, Fig. 1).

2. **Review host logs.** I examined web access, service, and authentication logs. Five selected web requests contained scanner markers. A separate count of 108,099 lines matched an address pattern anywhere in each line, so it cannot establish an exact request count for one client. The service excerpts showed startup messages and two empty client-specific log files. The authentication excerpt recorded my collection commands, showing that the examination changed the live log (pp. 3–5, Figs. 2–3).

3. **Inspect filesystem changes and account records.** The search counted 59 files modified within a rolling two-hour window on one filesystem. A separate listing showed only the first 22 sorted results outside the log directory. I also inspected the final three account entries and the administrative shell-history link. These checks were too narrow to rule out account changes or persistence (p. 6, Fig. 4).

4. **Record hashes and image the disk.** I reported using copies where possible and powering off the virtual machine before cloning its disk. The figure shows MD5 values calculated for four live log paths, a disk-cloning operation, and a SHA-256 value for the resulting image. It does not independently establish the power state or show a source-to-clone comparison (pp. 2, 7, Fig. 5).

**Evidence limits.** I reported arranging the findings on a timeline, but the report contains no consolidated event timeline or complete timed acquisition record. File modification times and timestamped log events therefore need to be interpreted separately. I also reported collecting without a write blocker or chain-of-custody form. This review relied on the report and its embedded screenshots. The original logs and disk image were unavailable for independent examination or rehashing (pp. 2, 4–7, Figs. 2–5).
