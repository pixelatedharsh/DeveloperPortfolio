# Developer Portfolio

**Name:** Harsh Raghav
**Roll No:** 2601660012
**Course:** BCA (Cyber Security)
**Project:** Capstone Project - Developer Portfolio

A GitHub repository that collects my practical work on Linux, Bash scripting, APIs with Python, and a personal portfolio page.

## Structure

| Folder | What it holds |
|---|---|
| `linux/` | `system_profile.md` (system details and binary conversion), `commands_output.txt` |
| `shellscripts/` | `sysinfo.sh`, `backup.sh`, `system_profile.sh`, `capture_outputs.sh` |
| `api/` | `fetch_api.py`, `api_data.json`, plus `github_profile.json` and `posts.json` after running the script |
| `portfolio/` | `index.html`, `style.css`, `resume.md`, `roadmap.md` |
| `report/` | `capstone_report.md` |
| `screenshots/` | Screenshots of each task |

## How to run

Run these on your own laptop, from inside the repository folder.

```bash
# 1) Linux: create the system profile and the commands output with real values
cd shellscripts
chmod +x *.sh
./system_profile.sh
./capture_outputs.sh

# 2) Shell scripts
./sysinfo.sh
./backup.sh ../portfolio        # creates backup_<date>_<time>.tar.gz and backup.log

# 3) API
cd ../api
pip install requests
python fetch_api.py

# 4) Portfolio: open portfolio/index.html in a browser
```

## Before you submit

- [ ] Run the scripts so `system_profile.md` and `commands_output.txt` hold real values
- [ ] Add the four screenshots listed in `screenshots/README.md`
- [ ] Fill the items in [square brackets] in `report/capstone_report.md`
