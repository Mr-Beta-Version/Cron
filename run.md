Use cron.

### 1. Open crontab

```bash
crontab -e
```

---

### 2. Add this line

```bash
* * * * * /usr/bin/python3 /full/path/test.py
```

---

### 3. Important fixes

#### Find correct python path

```bash
which python3
```

#### Find full script path

```bash
pwd
```

Then combine:

```
/home/user/test.py
```

---

### 4. Example final entry

```bash
* * * * * /usr/bin/python3 /home/walid/test.py
```

---

### 5. Debug if it doesn’t run

Redirect output:

```bash
* * * * * /usr/bin/python3 /home/walid/tg-message.py >> /home/walid/cron.log 2>&1
```

Check logs:

```bash
cat /home/walid/cron.log
```

---

### 6. Core rule

Cron runs in a minimal environment. Always use full paths for:

* python
* script
* files inside script
