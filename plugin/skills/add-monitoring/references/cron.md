# Linux cron

Replace `https://taskbeacon.io/ping/YOUR-JOB-ADDRESS` with the job's own address. Nothing else in these lines comes from the server.

```text
# crontab -e  (this example runs every day at 06:00)
0 6 * * *  curl -fsS -m 10 "https://taskbeacon.io/ping/YOUR-JOB-ADDRESS/start" >/dev/null; /path/to/your-job.sh; curl -fsS -m 10 "https://taskbeacon.io/ping/YOUR-JOB-ADDRESS/$?" >/dev/null
```
