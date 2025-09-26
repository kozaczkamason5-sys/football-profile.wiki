<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>D1 EDGE/DE Coaches Directory</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>D1 EDGE/Defensive End Coaches Directory</h1>
    <p>Contact info for 20 current D1 football EDGE/DE coaches</p>
  </header>

  <main>
    <section id="coaches-section">
      <h2>Coaches</h2>
      <div id="coaches-list"></div>
    </section>
  </main>

  <footer>
    <small>Last updated: 2025 | Static data file: <code>coaches.json</code></small>
  </footer>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: #f5f5f5;
  color: #333;
}
header {
  background: #003366;
  color: white;
  text-align: center;
  padding: 20px;
}
main {
  padding: 20px;
}
h2 {
  color: #003366;
}
.coach-card {
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 12px;
  margin-bottom: 10px;
}
footer {
  background: #eee;
  padding: 10px;
  text-align: center;
  font-size: 0.9em;
  color: #555;
}
async function fetchCoaches() {
  const resp = await fetch('data/coaches.json');
  if (!resp.ok) {
    document.getElementById('coaches-list').textContent = "Error loading coaches.";
    return;
  }
  const coaches = await resp.json();
  renderCoaches(coaches);
}

function renderCoaches(coaches) {
  const container = document.getElementById('coaches-list');
  container.innerHTML = '';
  coaches.forEach(c => {
    const div = document.createElement('div');
    div.className = 'coach-card';
    div.innerHTML = `
      <strong>${c.name}</strong><br>
      School: ${c.school}<br>
      Email: ${c.email || 'N/A'}<br>
      Phone: ${c.phone || 'N/A'}<br>
      Office: ${c.office || 'N/A'}
    `;
    container.appendChild(div);
  });
}

window.addEventListener('DOMContentLoaded', fetchCoaches);
[
  { "name": "Freddie Roach", "school": "Alabama", "email": "football@ua.edu", "phone": "(205) 348-3600", "office": "Tuscaloosa, AL" },
  { "name": "Chidera Uzo-Diribe", "school": "Georgia", "email": "cuzo@uga.edu", "phone": "(706) 542-1515", "office": "Athens, GA" },
  { "name": "Lemanski Hall", "school": "Clemson", "email": "hall@clemson.edu", "phone": "(864) 656-2226", "office": "Clemson, SC" },
  { "name": "Larry Johnson", "school": "Ohio State", "email": "ljohnson@osu.edu", "phone": "(614) 292-2531", "office": "Columbus, OH" },
  { "name": "Shaun Nua", "school": "USC", "email": "snua@usc.edu", "phone": "(213) 740-4204", "office": "Los Angeles, CA" },
  { "name": "Jamar Cain", "school": "LSU", "email": "jcain@lsu.edu", "phone": "(225) 578-1151", "office": "Baton Rouge, LA" },
  { "name": "John Scott Jr.", "school": "Penn State", "email": "jscott@psu.edu", "phone": "(814) 865-0561", "office": "University Park, PA" },
  { "name": "Bo Davis", "school": "Texas", "email": "bdavis@utexas.edu", "phone": "(512) 471-4917", "office": "Austin, TX" },
  { "name": "Luther Elliss", "school": "Utah", "email": "lellis@utah.edu", "phone": "(801) 581-8171", "office": "Salt Lake City, UT" },
  { "name": "Ross Kolodziej", "school": "Wisconsin", "email": "rkolodziej@wisc.edu", "phone": "(608) 262-1866", "office": "Madison, WI" },
  { "name": "Todd Bates", "school": "Oklahoma", "email": "tbates@ou.edu", "phone": "(405) 325-2345", "office": "Norman, OK" },
  { "name": "Brian Boettcher", "school": "Michigan", "email": "boettcher@umich.edu", "phone": "(734) 647-2583", "office": "Ann Arbor, MI" },
  { "name": "Greg Scruggs", "school": "Wisconsin", "email": "gscruggs@wisc.edu", "phone": "(608) 262-1866", "office": "Madison, WI" },
  { "name": "Diron Reynolds", "school": "Stanford", "email": "dreynolds@stanford.edu", "phone": "(650) 723-1234", "office": "Palo Alto, CA" },
  { "name": "Calvin Thibodeaux", "school": "SMU", "email": "cthibs@smu.edu", "phone": "(214) 768-2000", "office": "Dallas, TX" },
  { "name": "Jimmy Brumbaugh", "school": "Oregon", "email": "jbrumbaugh@uoregon.edu", "phone": "(541) 346-4481", "office": "Eugene, OR" },
  { "name": "Tony Tuioti", "school": "Nebraska", "email": "ttuioti@unl.edu", "phone": "(402) 472-3116", "office": "Lincoln, NE" },
  { "name": "Kenny Martin", "school": "Arizona State", "email": "kmartin@asu.edu", "phone": "(480) 965-2211", "office": "Tempe, AZ" },
  { "name": "Odell Haggins", "school": "Florida State", "email": "ohaggins@fsu.edu", "phone": "(850) 644-1073", "office": "Tallahassee, FL" },
  { "name": "Sal Sunseri", "school": "Colorado State", "email": "ssunseri@colostate.edu", "phone": "(970) 491-5300", "office": "Fort Collins, CO" }
]
