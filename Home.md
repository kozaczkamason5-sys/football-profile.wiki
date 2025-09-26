<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>College Coaches & 2026 Recruits</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>College Coaches & 2026 Recruits</h1>
  </header>

  <main>
    <section id="coaches-section">
      <h2>Current College Football Coaches</h2>
      <div id="coaches-list"></div>
    </section>

    <section id="recruits-section">
      <h2>Top 10 Recruits by Position (Class of 2026)</h2>
      <div class="controls">
        <label for="posSelect">Select Position:</label>
        <select id="posSelect"></select>
      </div>
      <div id="recruits-list"></div>
    </section>
  </main>

  <footer>
    <small>Data from <code>coaches.json</code> & <code>recruits.json</code></small>
  </footer>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #f4f4f9;
  color: #333;
}
header {
  background: #00274C;
  color: white;
  padding: 20px;
  text-align: center;
}
main {
  padding: 20px;
}
h2 {
  color: #00274C;
}
.coach-card, .recruit-card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 10px;
  background: white;
}
.controls {
  margin: 10px 0;
}
select {
  padding: 6px;
  font-size: 1em;
}
footer {
  padding: 10px;
  text-align: center;
  color: #666;
}
async function fetchJson(path) {
  const resp = await fetch(path);
  if (!resp.ok) throw new Error(`Failed to load ${path}: ${resp.status}`);
  return resp.json();
}

function renderCoaches(coaches) {
  const container = document.getElementById('coaches-list');
  container.innerHTML = '';
  coaches.forEach(c => {
    const div = document.createElement('div');
    div.className = 'coach-card';
    div.innerHTML = `
      <strong>${c.name}</strong> — ${c.school}<br>
      Email: ${c.email || 'N/A'}<br>
      Phone: ${c.phone || 'N/A'}<br>
      Office: ${c.office || 'N/A'}
    `;
    container.appendChild(div);
  });
}

function setupPositionSelect(positions) {
  const sel = document.getElementById('posSelect');
  positions.forEach(pos => {
    const opt = document.createElement('option');
    opt.value = pos;
    opt.textContent = pos;
    sel.appendChild(opt);
  });
  sel.addEventListener('change', () => {
    renderRecruits(currentRecruits[sel.value], sel.value);
  });
}

function renderRecruits(list, posName) {
  const container = document.getElementById('recruits-list');
  container.innerHTML = `<h3>${posName}</h3>`;
  list.forEach(r => {
    const div = document.createElement('div');
    div.className = 'recruit-card';
    div.innerHTML = `
      #${r.rank} — <strong>${r.name}</strong><br>
      Height: ${r.height || 'N/A'}, Rating: ${r.rating || 'N/A'}<br>
      Committed to: ${r.committed || 'Uncommitted'}<br>
      <a href="${r.source}" target="_blank">Source</a>
    `;
    container.appendChild(div);
  });
}

let currentRecruits = {};

async function init() {
  try {
    const coaches = await fetchJson('data/coaches.json');
    renderCoaches(coaches);

    currentRecruits = await fetchJson('data/recruits.json');
    const positions = Object.keys(currentRecruits);
    setupPositionSelect(positions);

    if (positions.length) {
      const sel = document.getElementById('posSelect');
      sel.value = positions[0];
      renderRecruits(currentRecruits[positions[0]], positions[0]);
    }
  } catch (err) {
    console.error('Error initializing:', err);
    document.getElementById('coaches-list').textContent = 'Error loading data.';
  }
}

window.addEventListener('DOMContentLoaded', init);
[
  {
    "name": "Nick Saban",
    "school": "Alabama",
    "email": "football@ua.edu",
    "phone": "(205) 348-3000",
    "office": "Tuscaloosa, AL"
  },
  {
    "name": "Kirby Smart",
    "school": "Georgia",
    "email": "coachsmart@uga.edu",
    "phone": "(706) 542-1515",
    "office": "Athens, GA"
  },
  {
    "name": "Dabo Swinney",
    "school": "Clemson",
    "email": "tigerfootball@clemson.edu",
    "phone": "(864) 656-2226",
    "office": "Clemson, SC"
  },
  {
    "name": "Ryan Day",
    "school": "Ohio State",
    "email": "football@osu.edu",
    "phone": "(614) 292-2531",
    "office": "Columbus, OH"
  },
  {
    "name": "Lincoln Riley",
    "school": "USC",
    "email": "uscfootball@usc.edu",
    "phone": "(213) 740-4204",
    "office": "Los Angeles, CA"
  },
  {
    "name": "Brian Kelly",
    "school": "LSU",
    "email": "lsufootball@lsu.edu",
    "phone": "(225) 578-1151",
    "office": "Baton Rouge, LA"
  },
  {
    "name": "James Franklin",
    "school": "Penn State",
    "email": "football@psu.edu",
    "phone": "(814) 865-0561",
    "office": "University Park, PA"
  },
  {
    "name": "Steve Sarkisian",
    "school": "Texas",
    "email": "texasfootball@utexas.edu",
    "phone": "(512) 471-4917",
    "office": "Austin, TX"
  },
  {
    "name": "Kyle Whittingham",
    "school": "Utah",
    "email": "utahfootball@utah.edu",
    "phone": "(801) 581-8171",
    "office": "Salt Lake City, UT"
  },
  {
    "name": "Luke Fickell",
    "school": "Wisconsin",
    "email": "football@wisc.edu",
    "phone": "(608) 262-1866",
    "office": "Madison, WI"
  }
]
{
  "QB": [
    {
      "rank": 1,
      "name": "Faizon Brandon",
      "height": "6-3.5 / 200",
      "rating": "98",
      "committed": "Tennessee",
      "source": "https://247sports.com/"
    }
    /* add 2-10 */
  ],
  "EDGE": [
    {
      "rank": 1,
      "name": "Zion Elee",
      "height": "6-3.5 / 220",
      "rating": "98.60",
      "committed": "Maryland",
      "source": "https://en.wikipedia.org/wiki/Zion_Elee"
    }
    /* add 2-10 */
  ],
  "OL": [
    {
      "rank": 1,
      "name": "Jackson Cantwell",
      "height": "6-7.5 / 315",
      "rating": "98.55",
      "committed": "Miami (FL)",
      "source": "https://on3.com/"
    }
  ],
  "DL": [],
  "WR": [],
  "RB": [],
  "LB": []
}
# Coaches + 2026 Recruits Website

Static site showing:
- 10 current college football coaches and contact info
- Top 10 recruits by position (Class of 2026) for QB, EDGE, OL, DL, WR, RB, LB

## Setup
1. Create a GitHub repository (e.g. `football-profile`).
2. Copy these files into it.
3. Commit & push.
4. Go to Settings → Pages → enable Pages from `main` branch → `/root`.
5. Your site will be live at:
   `https://<your-username>.github.io/football-profile/`

## Updating
- Edit `data/coaches.json` to change coaches.
- Edit `data/recruits.json` to add top 10 recruits for each position.

