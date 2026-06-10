# Cron
Schedule Task In Linux

Cron is a time-based job scheduler in Linux used to execute commands or scripts automatically at fixed times, dates, or intervals.

### Core concept

A background service called `cron daemon (crond)` runs continuously and checks a configuration table called **crontab**.

---

## 1. Crontab format

Each job line follows this structure:

```
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week (0–7) (Sunday = 0 or 7)
│ │ │ └──── Month (1–12)
│ │ └────── Day of month (1–31)
│ └──────── Hour (0–23)
└────────── Minute (0–59)
```

Example:

```
30 2 * * * /home/user/backup.sh
```

Runs daily at 02:30 AM.

---

## 2. Common patterns

```
* * * * *        every minute
0 * * * *        every hour
0 0 * * *        daily at midnight
*/5 * * * *      every 5 minutes
0 9 * * 1-5      weekdays at 9 AM
```

---

## 3. Managing crontab

Edit jobs:

```
crontab -e
```

View jobs:

```
crontab -l
```

Remove all jobs:

```
crontab -r
```

For another user (root only):

```
crontab -u username -e
```

---

## 4. System-wide cron

Files:

```
/etc/crontab
/etc/cron.d/
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

System crontab format includes **user field**:

```
* * * * * root /path/script.sh
```

---

## 5. Logging & debugging

Check execution logs:

```
grep CRON /var/log/syslog
```

or

```
journalctl -u cron
```

Debug common issues:

* Wrong path (use full absolute paths)
* Missing execute permission (`chmod +x script.sh`)
* Environment variables not loaded
* Shell differences (`/bin/sh` vs `/bin/bash`)

---

## 6. Environment behavior

Cron runs in a minimal environment:

* No `.bashrc`
* No GUI variables
* Limited PATH

Fix:

```
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

---

## 7. Security relevance (important in cybersecurity)

Cron is frequently abused:

* Persistence mechanism in Linux malware
* Hidden jobs in:

  ```
  crontab -l
  /etc/cron*
  ```
* Attackers often use:

  ```
  @reboot malicious.sh
  ```

Detection:

```
cat /var/spool/cron/*
ls -la /etc/cron*
```

---

## 8. Advanced alternatives

* `systemd timers` (modern replacement)
* `at` command (one-time scheduling)
* `anacron` (for machines not always on)

---

## 9. Example real use cases

```
0 3 * * * /usr/bin/python3 /opt/scripts/db_backup.py
*/10 * * * * /opt/scripts/health_check.sh
@reboot /opt/scripts/startup.sh
```

---

Cron is deterministic execution automation layer in Linux; it operates at OS scheduler level, not application level.
