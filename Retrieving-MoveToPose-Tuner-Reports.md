# 📥 Retrieving MoveToPose Tuner Logs from the roboRIO

This guide explains how to SSH into the roboRIO, locate the tuner’s log files, and download them to your computer using `scp`. These steps work on Windows PowerShell, CMD, macOS Terminal, and Linux shells.

---

## 1. Connect to the roboRIO via SSH

If your robot is connected over Ethernet/USB and your team number is **1507**, run:

```bash
ssh admin@10.15.7.2
```

The first time you connect, you may see:

```
The authenticity of host '10.15.7.2' can't be established.
Are you sure you want to continue connecting (yes/no)? yes
```

Type `yes` and press Enter.

You should now see:

```
NI Linux Real-Time (run mode)
admin@roboRIO-1507-FRC:~#
```

---

## 2. Navigate to the MoveToPose tuner logs

The tuner writes all logs to:

```
/home/lvuser/movelogs
```

Move into that directory:

```bash
cd /home/lvuser/movelogs
```

List the files:

```bash
ls
```

You should see files like:

```
movelog_20260221_141351.csv
movelog_20260221_141400.csv
movelog_report_20260221_141401.txt
```

---

## 3. Download log files to your computer using `scp`

Open a **second** terminal window on your computer (not inside SSH).  
Navigate to the folder where you want the logs saved:

```bash
cd C:\Users\<YourName>\Documents\1507\movelogs
```

### Download a single report file

```bash
scp admin@10.15.7.2:/home/lvuser/movelogs/movelog_report_20260221_141401.txt .
```

The `.` means “download it to the folder I’m currently in.”

### Download a zipped bundle (if you created one)

```bash
scp admin@10.15.7.2:/home/lvuser/movelogs.zip .
```

### Download the entire folder (recursive)

If you want the whole directory:

```bash
scp -r admin@10.15.7.2:/home/lvuser/movelogs .
```

> If you forget the `-r`, you’ll get the error:  
> **“not a regular file”** — because folders must be copied recursively.

---

## 4. Verifying the downloaded files

Once the transfer completes, list your local directory:

```bash
ls
```

You should see your `.csv` and `.txt` report files, for example:

```
Report 1.txt
movelog_report_20260221_143627.txt
movelog_report_20260221_143909.txt
```

These are now ready to open in your analyzer or text editor.

---

## 5. (Optional) Cleaning old logs from the roboRIO

If logs accumulate, you can delete them from the roboRIO:

```bash
rm -rf /home/lvuser/movelogs/*
```

This clears only the tuner logs and is safe to run.