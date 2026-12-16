# work-day-tracker

Little page I made to stay on track on WFH days.

https://bquested.github.io/work-day-tracker/

Timer at the top. Either a straight focus block or flip between work and personal stuff (I mostly do 10 work / 5 personal). There's a "got distracted" button so I can't lie to myself.

Space starts/pauses, D logs a distraction, ? shows the rest of the shortcuts. Few different timer sounds, plus an optional heads-up ping a minute before the end.

Below that I put in my numbers first thing in the morning (diaries due, overdue, inbox, CCTV reviews left) and again at the end of the day with emails sent and CCTV done. Trends section charts the last 2 weeks / 6 weeks / 3 months so I can see if overdue diaries and the inbox are actually going down, plus this week vs last week. History table at the bottom, can copy it out as CSV.

It's just one html file, no build, nothing to install. Everything saves to the browser.

## Syncing between computers

Optional. Keeps a copy in a private repo so home and work stay the same.

1. Make a private repo (mine's `work-day-data`)
2. GitHub > Settings > Developer settings > Fine-grained tokens > Generate new token
   - Repository access: only select repositories, pick the data repo
   - Permissions: Contents, read and write
3. On the page: History > Sync with GitHub, put in the repo name and paste the token

Do step 3 on each computer. The token only gets saved in that browser.
