# TaskBeacon for Claude

TaskBeacon watches scheduled scripts and data jobs (Python, R, Stata, SAS, SPSS, PowerShell, Batch, Node.js, cron, Excel VBA) and integrations such as Power BI and dbt Cloud, and alerts you when a job fails, doesn't run, runs late or sends odd data. It also watches websites and APIs: whether they answer, how fast, and when the SSL certificate and the domain expire. This plugin connects Claude to your TaskBeacon account.

## Use it

- Ask "What failed last night?" and Claude lists the jobs with a problem, the reason and the error text your script sent.
- Ask "Why did the CRM import load only 12 rows today?" and Claude compares the latest run with earlier ones.
- Ask "Watch example.com and tell me if it goes down". Claude starts a website check (you confirm it); only the address is needed, no code. Later ask "Is my website up?".
- Paste a scheduled script and ask "Add monitoring to this". Claude creates the job (you confirm it) and puts the reporting lines into your script.
- Ask "Which jobs were flaky this month?" or "What didn't run while the server was down?".
- Ask "Monitor all my scheduled scripts". Where Claude may run commands and edit files on your computer (Claude Code, Cowork), it lists your Task Scheduler or cron jobs, and after you confirm the list it creates one job per script, adds the lines (you review each change) and checks that the first report arrives. In a chat without that access, you paste the list and the scripts and get the changed scripts back.

## What's inside

- The TaskBeacon connector: the remote MCP server at `https://taskbeacon.io/mcp`. You sign in with your TaskBeacon account and choose whether Claude may only read or also set up jobs. Reading works on every plan; creating jobs and website checks, pausing or resuming them and changing a schedule are on Pro and Team. Nothing can be deleted through it.
- The reporting lines for each language, in `skills/add-monitoring/references/`: everything that goes into your script is in this plugin, and the server gives only your job's address. Claude never runs or inserts code returned by the server.
- Five skills: `check-failures` (what failed and why), `add-monitoring` (one script), `monitor-everything` (all scheduled scripts on a machine, with a wrapper for programs you don't want to change), `review-stability` (which jobs are flaky or slower) and `catch-up-missed` (what didn't run while a machine was off).

## Data

The plugin runs nothing on its own. When you ask to monitor everything and allow it, Claude reads your scheduler's list (`schtasks /query` or `crontab -l`) and adds the plugin's reporting lines to your scripts on your computer, each change shown to you first and saved only after you agree. It never changes Task Scheduler or cron: for a wrapper it shows you the new action or cron line and you make that change. After missed runs it can start a job again, only the ones you name. Your scheduler's list stays in your conversation, and TaskBeacon receives only the jobs you confirm. Claude sends your questions' tool calls to taskbeacon.io over HTTPS with your sign-in token, and receives your jobs' names, statuses, schedules, run times, the numbers and error text your scripts sent, and the job's address. The answer also holds the same reporting lines for apps without this plugin; the plugin ignores them and uses its own. TaskBeacon stores nothing from your conversation. Disconnect any time in Settings → AI assistants on taskbeacon.io. Privacy notice: https://taskbeacon.io/privacy/

Docs: https://taskbeacon.io/docs/ai-assistants/ · Support: support@taskbeacon.io
