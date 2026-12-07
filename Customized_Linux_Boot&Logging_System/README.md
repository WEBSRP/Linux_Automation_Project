# Project 5 — Customized Linux Boot and Logging System

This L&T EduTech Semester 3 project uses a Lubuntu guest on QEMU/KVM to make startup activity visible, retain logs across reboots, and diagnose a systemd service failure. The [submission report](Project%205%20-%20Customized%20Linux%20Boot%20and%20Logging%20System.pdf) contains the full walkthrough and test matrix.

## GRUB and startup diagnostics

The [original GRUB defaults](backups/grub-original.conf) used a hidden menu and `quiet splash`. The [project GRUB defaults](configurations/grub.conf) display a 15-second menu labeled `Project 5 - Lubuntu` and pass `loglevel=7 systemd.show_status=1` to show kernel messages and systemd startup status. Both the [current boot journal](logs/current-boot.log) and the [previous boot journal](logs/previous-boot.log) record those kernel parameters.

The lab also shows a one-time GRUB edit with `systemd.unit=multi-user.target`, followed by a text login and a later return to the graphical target. The active systemd target during the text login was not recorded. See the [GRUB menu](screenshots/Screenshot%20From%202026-12-06%2021-54-55.png), [temporary boot edit](screenshots/Screenshot%20From%202026-12-06%2022-03-28.png), and [text login](screenshots/Screenshot%20From%202026-12-06%2022-04-52.png).

## Logging and rotation

| Component | Saved configuration | Recorded result |
| --- | --- | --- |
| journald | [Persistent journal drop-in](configurations/90-project5.conf) enables disk storage, compression, a 200 MB journal limit, and a seven-day retention policy. | A tagged marker was retrieved from the [previous boot](screenshots/Screenshot%20From%202026-12-06%2022-15-15.png) after reboot. |
| rsyslog | [Routing rules](configurations/10-project5.conf) send all `local0` messages to `/var/log/project5.log` and also send `err` and higher-priority messages to `/var/log/project5-errors.log`. | [The priority test](screenshots/Screenshot%20From%202026-12-06%2022-21-04.png) shows all five test messages in the general log and the two highest-priority messages in the error log. |
| logrotate | [Rotation policy](configurations/logrotate.conf) schedules daily rotation for both files, keeps seven rotations, delays compression, and signals rsyslog to reopen the files. | [One rotation](screenshots/Screenshot%20From%202026-12-06%2022-27-52.png) was captured. The [general log](logs/custom-system.log) and [error log](logs/custom-errors.log) show that both files received new messages afterward. |

## Service failure and recovery

The [unit journal](logs/troubleshooting.log) records `project5-demo.service` exiting with status `1`, restarting successfully after repair, and starting successfully on later boots. The saved [repaired unit](configurations/project5-demo.service) is a `oneshot` service that runs `/usr/bin/true` and remains `active (exited)` after a successful start. The [failed-unit listing](screenshots/Screenshot%20From%202026-12-06%2022-30-43.png) and [successful restart](screenshots/Screenshot%20From%202026-12-06%2022-31-41.png) show the before-and-after states.

## Review the lab on Lubuntu

The lab used the GRUB defaults in `/etc/default/grub`, a journald drop-in under `/etc/systemd/journald.conf.d/`, an rsyslog rule under `/etc/rsyslog.d/`, a logrotate rule under `/etc/logrotate.d/`, and a local service under `/etc/systemd/system/`. Compare the saved configurations and follow the submission report when reproducing the lab in a VM. To inspect the running system after the lab setup, use the checks below.

```bash
cat /proc/cmdline
journalctl --list-boots
journalctl -b -1 -t Project5
systemctl --failed
journalctl -u project5-demo.service
systemctl list-timers logrotate.timer
systemd-analyze time
```

The [boot timing](logs/boot-time.txt) records **5.546 seconds** for one measured startup. See the [boot chart](boot-analysis.svg) for the timeline and the [boot performance listing](logs/boot-performance.txt) for the individual entries. The lab did not verify rescue-shell recovery, seven-day journal expiry, or compression across later rotations.

[Back to the project index and contributor credits](../README.md)
