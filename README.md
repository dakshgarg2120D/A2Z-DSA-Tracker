# A2Z DSA + Codeforces Tracker

A shared, live progress tracker for a 34-day Striver A2Z DSA sprint with daily Codeforces practice. Built for four friends: Daksh, Mayank, Bhavya and Naman.

It is a single index.html file with no build step. Progress is stored in a free Firebase Realtime Database, so everyone sees each other's updates live.

Features
Name picker: choose who you are when you open the page. Your choice is remembered, and "Switch user" lets you change it.
Live team view: the "Viewing progress of" dropdown (or the team cards) shows anyone's table, streaks and notes. Other people's data is read-only.
Daily checklist: Sheet AM (3h), Sheet PM (1.5h), Codeforces contest, Revise (0.5h) and a separate Matiks streak.
Streaks: a day counts when Sheet AM, Sheet PM, CF and Revise are all done. Tap the CF box to cycle ✓ (done), ✗ (no contest today, still counts) and empty.
Daily notes: write what you learned or got stuck on. Notes save when you click out of the box.
Personal start date: each person sets their own start date, and all dates, "Today" highlighting and streaks adjust to it.
Auto-refresh: the page checks for updates every 4 seconds.
Dark mode: follows your device setting.
How a day works
Item	What to do
Sheet AM / PM	5–6 A2Z problems a day. Try 30–40 min on your own before looking at a solution.
CF	On a Div 2/3/4 contest day, give the live contest (2–2.5 hrs) and upsolve. Otherwise solve 2 problems rated 800–1200.
Revise	Re-read today's problems and note the patterns you struggled with.
Backlog days	Days 17, 29 and 30 are for finishing skipped problems.
Setup
1. Create the Firebase database
Go to console.firebase.google.com and create a project.
Open Build → Realtime Database → Create Database and choose any location.
On the Rules tab, paste the following and click Publish:
json
{ "rules": { ".read": true, ".write": true } }
On the Data tab, copy the database URL, for example https://your-project-default-rtdb.firebaseio.com.
2. Add the URL to the app

In index.html, find this line and paste your URL between the quotes (no trailing slash):

js
var DB_URL = "";

If DB_URL is left empty, the app still works but saves only in your own browser, and a banner says so.

3. Host on GitHub Pages
Create a new public repository and upload index.html (the name must be exactly index.html).
Go to Settings → Pages, set Source to Deploy from a branch, choose main and / (root), then click Save.
After a minute or two, your site is live at https://<your-username>.github.io/<repo-name>/.
Share the link with the group.
Data layout
users/
  Daksh/
    start: "2026-11-28"
    d0: { 0: true, 1: true, 2: 1, 3: true, 4: false, n: "my note" }
    d1: { ... }
  Mayank/ ...

For each day, 0 is Sheet AM, 1 is Sheet PM, 2 is CF (1 = done, 2 = no contest), 3 is Revise, 4 is Matiks and n is the note.

Security note

The database rules are open, so anyone who finds the URL can read or edit the data. The names are chosen from buttons, so anyone can also pick someone else's name. This is fine for a small friends-only tracker, but don't write anything private in the notes. For stricter access, add Firebase Authentication and tighten the rules.

After the 34 days
Month 2: Heaps, Greedy, Binary Trees, BST
Month 3: Graphs, DP (about 3 weeks), Tries, Advanced Strings
Tech

Plain HTML, CSS and JavaScript, with Firebase Realtime Database accessed through its REST API. No frameworks and no dependencies.
