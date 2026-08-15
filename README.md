<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Cricket Champions League</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background: #f1f5f3;
    color: #17251e;
}

/* HEADER */
header {
    background: linear-gradient(135deg, #063d23, #08733f);
    color: white;
    padding: 25px 5%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 20px;
}

.logo-area {
    display: flex;
    align-items: center;
    gap: 15px;
}

.logo {
    width: 70px;
    height: 70px;
    border-radius: 50%;
    background: #ffd700;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 40px;
    box-shadow: 0 4px 15px #0005;
}

header h1 {
    font-size: 30px;
}

header p {
    margin-top: 5px;
    opacity: .9;
}

/* NAVIGATION */
nav {
    background: #042c1a;
    padding: 14px 5%;
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
    position: sticky;
    top: 0;
    z-index: 100;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: #ffd700;
}

/* COMMON */
.container {
    width: 92%;
    max-width: 1200px;
    margin: auto;
}

section {
    padding: 45px 0;
}

.section-title {
    text-align: center;
    color: #075e35;
    margin-bottom: 25px;
    font-size: 28px;
}

/* HERO */
.hero {
    margin-top: 25px;
    border-radius: 20px;
    padding: 60px 20px;
    text-align: center;
    color: white;
    background:
        linear-gradient(#063d23dd, #08733fcc),
        url("https://images.unsplash.com/photo-1531415074968-036ba1b575da?auto=format&fit=crop&w=1400&q=80")
        center/cover;
    box-shadow: 0 8px 25px #0003;
}

.hero h2 {
    font-size: 42px;
    margin-bottom: 12px;
}

.hero p {
    font-size: 18px;
}

.btn {
    display: inline-block;
    margin-top: 20px;
    padding: 12px 22px;
    border: none;
    border-radius: 8px;
    background: #ffd700;
    color: #17251e;
    font-weight: bold;
    cursor: pointer;
}

.btn:hover {
    background: white;
}

/* LIVE SCORE */
.live-box {
    background: #101714;
    color: white;
    padding: 30px;
    border-radius: 15px;
    text-align: center;
    box-shadow: 0 5px 15px #0004;
}

.live {
    color: #ff4d4d;
    font-weight: bold;
}

.score {
    font-size: 45px;
    color: #ffd700;
    margin: 15px 0;
}

.score-controls button {
    padding: 10px 15px;
    margin: 5px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
}

/* CARDS */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 14px;
    box-shadow: 0 4px 15px #0002;
}

.card:hover {
    transform: translateY(-4px);
    transition: .2s;
}

.team-logo {
    font-size: 45px;
    text-align: center;
}

.card h3 {
    text-align: center;
    color: #075e35;
    margin: 10px 0;
}

.players {
    margin-top: 12px;
    padding-left: 20px;
}

.players li {
    margin: 5px 0;
}

/* MATCHES */
.match {
    border-left: 6px solid #08733f;
}

.match-date {
    color: #777;
    font-size: 14px;
    margin-bottom: 10px;
}

.vs {
    text-align: center;
    font-weight: bold;
    margin: 10px 0;
    color: #075e35;
}

/* TABLE */
.table-container {
    overflow-x: auto;
    background: white;
    border-radius: 12px;
    box-shadow: 0 4px 15px #0002;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 650px;
}

th {
    background: #075e35;
    color: white;
    padding: 14px;
}

td {
    padding: 13px;
    text-align: center;
    border-bottom: 1px solid #ddd;
}

tr:hover {
    background: #eef8f2;
}

/* FORM */
.form-box {
    background: white;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 4px 15px #0002;
    margin-bottom: 25px;
}

.form-box h3 {
    color: #075e35;
    margin-bottom: 15px;
}

input, select {
    width: 100%;
    padding: 12px;
    margin: 7px 0;
    border: 1px solid #ccc;
    border-radius: 7px;
    font-size: 15px;
}

.delete-btn {
    background: #d62828;
    color: white;
    border: none;
    padding: 7px 12px;
    border-radius: 5px;
    cursor: pointer;
}

/* STANDINGS */
.champion {
    background: linear-gradient(135deg, #ffd700, #fff0a3);
    text-align: center;
    padding: 30px;
    border-radius: 15px;
    margin-bottom: 25px;
}

.champion h2 {
    color: #684f00;
}

/* FOOTER */
footer {
    background: #042c1a;
    color: white;
    text-align: center;
    padding: 30px 10px;
    margin-top: 30px;
}

footer p {
    margin: 7px;
}

/* MOBILE */
@media (max-width: 650px) {

    header {
        justify-content: center;
        text-align: center;
    }

    .logo-area {
        flex-direction: column;
    }

    header h1 {
        font-size: 24px;
    }

    nav {
        gap: 12px;
    }

    nav a {
        font-size: 13px;
    }

    .hero h2 {
        font-size: 30px;
    }

    .score {
        font-size: 35px;
    }

    section {
        padding: 30px 0;
    }
}
</style>
</head>

<body>

<!-- HEADER -->
<header>

    <div class="logo-area">
        <div class="logo">🏏</div>

        <div>
            <h1 id="tournamentTitle">
                Cricket Champions League
            </h1>

            <p>🏆 The Ultimate Cricket Competition</p>
        </div>
    </div>

    <button class="btn" onclick="changeTournamentName()">
        ✏️ Change Name
    </button>

</header>

<!-- NAVIGATION -->
<nav>

    <a href="#home">Home</a>
    <a href="#live">Live Score</a>
    <a href="#teams">Teams</a>
    <a href="#matches">Matches</a>
    <a href="#points">Points Table</a>
    <a href="#admin">Add Teams</a>

</nav>

<div class="container">

<!-- HERO -->
<section id="home">

    <div class="hero">

        <h2>🏏 Cricket Champions League</h2>

        <p>
            Welcome to the official tournament website.
        </p>

        <p>
            Follow teams, players, matches, scores and standings.
        </p>

        <a href="#live" class="btn">
            🔴 View Live Score
        </a>

    </div>

</section>


<!-- LIVE SCORE -->
<section id="live">

    <h2 class="section-title">
        🔴 LIVE SCORE
    </h2>

    <div class="live-box">

        <p class="live">● LIVE MATCH</p>

        <h2 id="liveTeams">
            Team Lions vs Team Tigers
        </h2>

        <div class="score" id="score">
            156/4
        </div>

        <p id="overs">
            18.4 Overs
        </p>

        <p>
            Current Run Rate:
            <strong id="runRate">8.35</strong>
        </p>

        <div class="score-controls">

            <button onclick="addRuns(1)">+1 Run</button>
            <button onclick="addRuns(2)">+2 Runs</button>
            <button onclick="addRuns(4)">+4 Runs</button>
            <button onclick="addRuns(6)">+6 Runs</button>
            <button onclick="wicket()">Wicket</button>

        </div>

    </div>

</section>


<!-- TEAMS -->
<section id="teams">

    <h2 class="section-title">
        👥 TEAMS & PLAYERS
    </h2>

    <div class="grid" id="teamList">

        <div class="card">

            <div class="team-logo">🦁</div>

            <h3>Team Lions</h3>

            <ul class="players">

                <li>Rahul - Captain</li>
                <li>Arjun</li>
                <li>Rohit</li>
                <li>Vikram</li>
                <li>Kiran</li>

            </ul>

        </div>


        <div class="card">

            <div class="team-logo">🐯</div>

            <h3>Team Tigers</h3>

            <ul class="players">

                <li>Aditya - Captain</li>
                <li>Varun</li>
                <li>Manoj</li>
                <li>Surya</li>
                <li>Ajay</li>

            </ul>

        </div>


        <div class="card">

            <div class="team-logo">🦅</div>

            <h3>Team Eagles</h3>

            <ul class="players">

                <li>Charan - Captain</li>
                <li>Ravi</li>
                <li>Vijay</li>
                <li>Teja</li>
                <li>Prakash</li>

            </ul>

        </div>


        <div class="card">

            <div class="team-logo">🐉</div>

            <h3>Team Dragons</h3>

            <ul class="players">

                <li>Chethan - Captain</li>
                <li>Abhinav</li>
                <li>Manish</li>
                <li>Rakesh</li>
                <li>Harsha</li>

            </ul>

        </div>

    </div>

</section>


<!-- MATCH SCHEDULE -->
<section id="matches">

    <h2 class="section-title">
        📅 MATCH SCHEDULE
    </h2>

    <div class="grid" id="matchList">

        <div class="card match">

            <p class="match-date">
                📅 20 August 2026 | ⏰ 9:00 AM
            </p>

            <h3>🦁 Team Lions</h3>

            <div class="vs">VS</div>

            <h3>🐯 Team Tigers</h3>

            <p>📍 Main Cricket Ground</p>

        </div>


        <div class="card match">

            <p class="match-date">
                📅 21 August 2026 | ⏰ 9:00 AM
            </p>

            <h3>🦅 Team Eagles</h3>

            <div class="vs">VS</div>

            <h3>🐉 Team Dragons</h3>

            <p>📍 Main Cricket Ground</p>

        </div>


        <div class="card match">

            <p class="match-date">
                📅 22 August 2026 | ⏰ 2:00 PM
            </p>

            <h3>🦁 Team Lions</h3>

            <div class="vs">VS</div>

            <h3>🦅 Team Eagles</h3>

            <p>📍 Main Cricket Ground</p>

        </div>

    </div>

</section>


<!-- POINTS TABLE -->
<section id="points">

    <h2 class="section-title">
        🏆 POINTS TABLE
    </h2>

    <div class="table-container">

        <table>

            <thead>

                <tr>

                    <th>Pos</th>
                    <th>Team</th>
                    <th>P</th>
                    <th>W</th>
                    <th>L</th>
                    <th>NR</th>
                    <th>Pts</th>
                    <th>NRR</th>

                </tr>

            </thead>

            <tbody id="pointsTable">

                <tr>

                    <td>1</td>
                    <td>🦁 Lions</td>
                    <td>2</td>
                    <td>2</td>
                    <td>0</td>
                    <td>0</td>
                    <td>4</td>
                    <td>+1.45</td>

                </tr>

                <tr>

                    <td>2</td>
                    <td>🐯 Tigers</td>
                    <td>2</td>
                    <td>1</td>
                    <td>1</td>
                    <td>0</td>
                    <td>2</td>
                    <td>+0.45</td>

                </tr>

                <tr>

                    <td>3</td>
                    <td>🦅 Eagles</td>
                    <td>2</td>
                    <td>1</td>
                    <td>1</td>
                    <td>0</td>
                    <td>2</td>
                    <td>-0.15</td>

                </tr>

                <tr>

                    <td>4</td>
                    <td>🐉 Dragons</td>
                    <td>2</td>
                    <td>0</td>
                    <td>2</td>
                    <td>0</td>
                    <td>0</td>
                    <td>-1.20</td>

                </tr>

            </tbody>

        </table>

    </div>

</section>


<!-- STANDINGS -->
<section>

    <h2 class="section-title">
        🥇 TOURNAMENT STANDINGS
    </h2>

    <div class="champion">

        <h2>🏆 CURRENT LEADER</h2>

        <h1>🦁 TEAM LIONS</h1>

        <p>4 Points • 2 Wins • NRR +1.45</p>

    </div>

</section>


<!-- ADMIN -->
<section id="admin">

    <h2 class="section-title">
        ➕ TOURNAMENT MANAGEMENT
    </h2>


    <!-- ADD TEAM -->
    <div class="form-box">

        <h3>👥 Add New Team</h3>

        <input
            type="text"
            id="teamName"
            placeholder="Enter team name"
        >

        <input
            type="text"
            id="teamPlayers"
            placeholder="Players separated by commas"
        >

        <button class="btn" onclick="addTeam()">
            ➕ Add Team
        </button>

    </div>


    <!-- ADD MATCH -->
    <div class="form-box">

        <h3>📅 Add New Match</h3>

        <input
            type="text"
            id="teamA"
            placeholder="Team A"
        >

        <input
            type="text"
            id="teamB"
            placeholder="Team B"
        >

        <input
            type="date"
            id="matchDate"
        >

        <input
            type="time"
            id="matchTime"
        >

        <input
            type="text"
            id="venue"
            placeholder="Venue"
        >

        <button class="btn" onclick="addMatch()">
            ➕ Add Match
        </button>

    </div>

</section>

</div>


<!-- FOOTER -->
<footer>

    <h2>🏏 Cricket Champions League</h2>

    <p>
        © 2026 Cricket Competition
    </p>

    <p>
        Built for cricket lovers ❤️
    </p>

</footer>


<script>

/* =========================
   TOURNAMENT NAME
========================= */

function changeTournamentName() {

    let name = prompt(
        "Enter your tournament name:"
    );

    if (name && name.trim() !== "") {

        document.getElementById(
            "tournamentTitle"
        ).innerText = name;

        document.querySelector(
            ".hero h2"
        ).innerText = "🏏 " + name;

        localStorage.setItem(
            "tournamentName",
            name
        );
    }
}


/* LOAD TOURNAMENT NAME */

let savedName =
    localStorage.getItem("tournamentName");

if (savedName) {

    document.getElementById(
        "tournamentTitle"
    ).innerText = savedName;

    document.querySelector(
        ".hero h2"
    ).innerText = "🏏 " + savedName;
}


/* =========================
   LIVE SCORE
========================= */

let runs = 156;
let wickets = 4;
let balls = 112;

function updateScore() {

    document.getElementById(
        "score"
    ).innerText =
        runs + "/" + wickets;

    let completedOvers =
        Math.floor(balls / 6);

    let remainingBalls =
        balls % 6;

    document.getElementById(
        "overs"
    ).innerText =
        completedOvers +
        "." +
        remainingBalls +
        " Overs";

    let oversDecimal =
        balls / 6;

    let rr =
        runs / oversDecimal;

    document.getElementById(
        "runRate"
    ).innerText =
        rr.toFixed(2);
}


function addRuns(value) {

    runs += value;

    balls++;

    updateScore();
}


function wicket() {

    if (wickets < 10) {

        wickets++;

        balls++;

        updateScore();
    }
}


/* =========================
   ADD TEAM
========================= */

function addTeam() {

    let name =
        document.getElementById(
            "teamName"
        ).value.trim();

    let players =
        document.getElementById(
            "teamPlayers"
        ).value.trim();

    if (!name) {

        alert("Please enter a team name.");

        return;
    }

    let playerArray =
        players
        ? players.split(",")
        : ["Player 1", "Player 2"];

    let list = "";

    playerArray.forEach(function(player) {

        list +=
            "<li>" +
            player.trim() +
            "</li>";

    });

    let card =
        document.createElement("div");

    card.className = "card";

    card.innerHTML =

        '<div class="team-logo">🏏</div>' +

        '<h3>' +
        name +
        '</h3>' +

        '<ul class="players">' +
        list +
        '</ul>' +

        '<button class="delete-btn" onclick="this.parentElement.remove()">' +
        'Delete' +
        '</button>';

    document
        .getElementById("teamList")
        .appendChild(card);

    document.getElementById(
        "teamName"
    ).value = "";

    document.getElementById(
        "teamPlayers"
    ).value = "";

    alert(
        name +
        " has been added successfully!"
    );
}


/* =========================
   ADD MATCH
========================= */

function addMatch() {

    let teamA =
        document.getElementById(
            "teamA"
        ).value.trim();

    let teamB =
        document.getElementById(
            "teamB"
        ).value.trim();

    let date =
        document.getElementById(
            "matchDate"
        ).value;

    let time =
        document.getElementById(
            "matchTime"
        ).value;

    let venue =
        document.getElementById(
            "venue"
        ).value.trim();

    if (!teamA || !teamB || !date) {

        alert(
            "Please enter both teams and the match date."
        );

        return;
    }

    let card =
        document.createElement("div");

    card.className =
        "card match";

    card.innerHTML =

        '<p class="match-date">' +
        '📅 ' + date +
        ' | ⏰ ' +
        (time || "TBA") +
        '</p>' +

        '<h3>🏏 ' +
        teamA +
        '</h3>' +

        '<div class="vs">VS</div>' +

        '<h3>🏏 ' +
        teamB +
        '</h3>' +

        '<p>📍 ' +
        (venue || "Venue TBA") +
        '</p>' +

        '<button class="delete-btn" onclick="this.parentElement.remove()">' +
        'Delete Match' +
        '</button>';

    document
        .getElementById("matchList")
        .appendChild(card);

    document.getElementById(
        "teamA"
    ).value = "";

    document.getElementById(
        "teamB"
    ).value = "";

    document.getElementById(
        "matchDate"
    ).value = "";

    document.getElementById(
        "matchTime"
    ).value = "";

    document.getElementById(
        "venue"
    ).value = "";

    alert("Match added successfully!");
}


/* INITIAL SCORE */

updateScore();

</script>

</body>
</html> 
