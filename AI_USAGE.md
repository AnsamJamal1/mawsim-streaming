# AI_USAGE — mawsim-streaming
The course allows AI assistants if their use is acknowledged in the report. Log of the sessions.

| Date | Tool | What it helped with (task id) | What I reviewed / changed / verified myself |
|---|---|---|---|
| 2026-12-14 | Claude (Anthropic) | Environment setup guidance: WSL2, Docker, Java 17, Python 3.11 with uv, GitHub login (T03) | I ran every command myself; the smoke test passed (1180 rows in MongoDB) |
| 2026-12-14/15 | Claude (Anthropic) | Drafted the code of T08, T09, T17-T20, T27-T29: Q1-Q5 jobs, pure logic, mock producer, tests, scripts and the documents | I created each file in my own repo, ran every job against local Kafka and MongoDB, and checked the results in MongoDB (960 readings, 2,660 windows and 1,351 alerts on the first run, 20 station states, 9 governorate-days, forecast alerts with lead_h 21 and 22). I ran the 17 tests, fixed misplaced folders and a .gitignore line, and ran the restart test (PASS). I committed everything under my own account. |
