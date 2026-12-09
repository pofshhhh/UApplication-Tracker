# UApplication Tracker

Keep track of your university applications in one page. Search for a university (e.g. "Harvard") and add it: its country, website, acceptance rate, SAT range and IELTS minimum are filled in. Enter your own SAT and IELTS once to see an estimated chance for each university. Then mark which requirements it asks for, add its deadlines, and tick things off.

**About the chance estimate:** it only uses your scores and the acceptance rate (where your SAT falls in the middle 50% of admitted students, and whether you meet the IELTS minimum). Grades, essays and activities are not counted. Schools under 15% acceptance are always a Reach. The figures in `universities.js` are approximate; check the official site and edit them in the app.

**Try it:** https://pofshhhh.github.io/UApplication-Tracker/

## Use it

Use the link above, or download the repo and open `index.html` in a browser (no server or install needed).

- **Dashboard**: a grid of every university and what it needs (personal statement, scholarship, letters, tests…), deadlines in the next 60 days with a countdown (red = 14 days or less), and deadlines that passed without being ticked.
- **Universities**: search and filter, click a card to edit. Each requirement has **Yes / No** (does this university ask for it?) and **Done**. Add your own requirements too.
- **Deadlines**: every date in one list, for a university or for anything else (SAT date, scholarship…).

Everything is saved in your browser (localStorage), not on a server. It does not sync between devices: use **Export** to save a backup file and **Import** to load it on another device.

`universities.js` holds the name suggestions; any university not in it can be typed by hand.
