# primary-sector-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Primary Sector | Commerce Education</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f5f8f5;
    color: #20352b;
}

header {
    background: #123c2c;
    color: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 23px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    font-size: 14px;
}

.hero {
    min-height: 440px;
    padding: 100px 10%;
    color: white;
    background: linear-gradient(90deg,
        rgba(10,45,30,.95),
        rgba(10,45,30,.45)),
        url('https://images.unsplash.com/photo-1500382017468-9049fed747ef?w=1600');
    background-size: cover;
    background-position: center;
}

.hero h1 {
    font-size: 52px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 18px;
    max-width: 600px;
    line-height: 1.7;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 13px 25px;
    background: #b8e986;
    color: #123c2c;
    text-decoration: none;
    border-radius: 7px;
    font-weight: bold;
}

section {
    padding: 65px 9%;
}

.section-title {
    text-align: center;
    font-size: 32px;
    margin-bottom: 15px;
    color: #164b35;
}

.subtitle {
    text-align: center;
    color: #65756b;
    margin-bottom: 35px;
}

.intro {
    max-width: 900px;
    margin: auto;
    text-align: center;
    line-height: 1.9;
    font-size: 17px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 22px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 14px;
    box-shadow: 0 5px 20px #0000000c;
    transition: .3s;
}

.card:hover {
    transform: translateY(-7px);
}

.card .emoji {
    font-size: 42px;
    margin-bottom: 15px;
}

.card h3 {
    margin-bottom: 12px;
    color: #17613e;
}

.card p {
    line-height: 1.7;
    color: #58665e;
}

.green-section {
    background: #e7f1e8;
}

.example {
    background: #123c2c;
    color: white;
    border-radius: 15px;
    padding: 30px;
    line-height: 1.9;
    margin-top: 25px;
}

ul {
    padding-left: 22px;
    line-height: 2;
}

.quiz {
    max-width: 700px;
    margin: auto;
    background: white;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 5px 20px #00000010;
}

.question {
    margin-bottom: 25px;
}

.question p {
    font-weight: bold;
    margin-bottom: 12px;
}

.question label {
    display: block;
    padding: 9px;
    cursor: pointer;
}

button {
    background: #17613e;
    color: white;
    border: none;
    padding: 13px 25px;
    border-radius: 7px;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background: #0d3925;
}

#result {
    margin-top: 20px;
    font-weight: bold;
    font-size: 18px;
}

footer {
    background: #123c2c;
    color: white;
    text-align: center;
    padding: 25px;
}

@media(max-width:700px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 7px;
        display: inline-block;
    }

    .hero h1 {
        font-size: 36px;
    }

    section {
        padding: 45px 6%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🌱 CommerceEdu</div>
    <nav>
        <a href="#about">About</a>
        <a href="#activities">Activities</a>
        <a href="#importance">Importance</a>
        <a href="#quiz">Quiz</a>
    </nav>
</header>

<div class="hero">
    <h1>THE PRIMARY SECTOR</h1>
    <p>
        Understanding the foundation of an economy.
        Explore how natural resources are used to produce
        essential goods and support millions of people.
    </p>
    <a href="#about" class="btn">Explore the Topic →</a>
</div>

<section id="about">
    <h2 class="section-title">What is the Primary Sector?</h2>
    <p class="subtitle">Class 11 Commerce | Economics</p>

    <div class="intro">
        The Primary Sector is the sector of an economy that
        directly uses natural resources to produce goods.
        It includes activities such as agriculture, fishing,
        forestry, mining and animal husbandry.

        <br><br>
        It is also known as the Agriculture and Allied Sector
        because many of its activities are related to farming
        and natural resources.
    </div>
</section>

<section class="green-section" id="activities">
    <h2 class="section-title">Major Activities</h2>
    <p class="subtitle">Explore the different types of primary activities.</p>

    <div class="cards">

        <div class="card">
            <div class="emoji">🌾</div>
            <h3>Agriculture</h3>
            <p>Growing crops such as wheat, rice, cotton and sugarcane.</p>
        </div>

        <div class="card">
            <div class="emoji">🐟</div>
            <h3>Fishing</h3>
            <p>Catching fish and other aquatic resources from rivers, lakes and seas.</p>
        </div>

        <div class="card">
            <div class="emoji">🌳</div>
            <h3>Forestry</h3>
            <p>Managing forests and collecting resources such as timber and bamboo.</p>
        </div>

        <div class="card">
            <div class="emoji">⛏️</div>
            <h3>Mining</h3>
            <p>Extracting minerals such as coal, iron ore and copper from the earth.</p>
        </div>

        <div class="card">
            <div class="emoji">🐄</div>
            <h3>Animal Husbandry</h3>
            <p>Raising animals for milk, eggs, meat and other useful products.</p>
        </div>

    </div>
</section>

<section id="importance">
    <h2 class="section-title">Importance of Primary Sector</h2>
    <p class="subtitle">Why is this sector important for India?</p>

    <div class="cards">
        <div class="card">
            <h3>01. Employment</h3>
            <p>Provides livelihood to a large number of people, especially in rural areas.</p>
        </div>

        <div class="card">
            <h3>02. Food Supply</h3>
            <p>Provides essential food products for the population.</p>
        </div>

        <div class="card">
            <h3>03. Raw Materials</h3>
            <p>Supplies raw materials to industries such as textiles and food processing.</p>
        </div>

        <div class="card">
            <h3>04. Economic Growth</h3>
            <p>Contributes to national income, trade and overall economic development.</p>
        </div>
    </div>

    <div class="example">
        <h2>🇮🇳 Indian Examples</h2>
        <p>
            • Punjab and Haryana – Wheat production<br>
            • West Bengal – Rice production<br>
            • Gujarat – Cotton production<br>
            • Rajasthan – Mining activities<br>
            • Kerala – Fishing and plantation activities
        </p>
    </div>
</section>

<section class="green-section">
    <h2 class="section-title">Key Features</h2>

    <div class="intro">
        <ul>
            <li>Depends directly on natural resources.</li>
            <li>Provides basic necessities such as food.</li>
            <li>Supplies raw materials to secondary industries.</li>
            <li>Includes agriculture and allied activities.</li>
            <li>Plays an important role in rural employment.</li>
        </ul>
    </div>
</section>

<section id="quiz">
    <h2 class="section-title">Test Your Knowledge</h2>
    <p class="subtitle">Take this short Class 11 Economics quiz!</p>

    <div class="quiz">

        <div class="question">
            <p>1. Which sector is directly related to natural resources?</p>
            <label><input type="radio" name="q1" value="a"> Secondary Sector</label>
            <label><input type="radio" name="q1" value="b"> Primary Sector</label>
            <label><input type="radio" name="q1" value="c"> Tertiary Sector</label>
        </div>

        <div class="question">
            <p>2. Which of these is a primary activity?</p>
            <label><input type="radio" name="q2" value="a"> Banking</label>
            <label><input type="radio" name="q2" value="b"> Teaching</label>
            <label><input type="radio" name="q2" value="c"> Fishing</label>
        </div>

        <div class="question">
            <p>3. Mining belongs to which sector?</p>
            <label><input type="radio" name="q3" value="a"> Primary Sector</label>
            <label><input type="radio" name="q3" value="b"> Secondary Sector</label>
            <label><input type="radio" name="q3" value="c"> Tertiary Sector</label>
        </div>

        <div class="question">
            <p>4. Which sector supplies raw materials to industries?</p>
            <label><input type="radio" name="q4" value="a"> Tertiary Sector</label>
            <label><input type="radio" name="q4" value="b"> Primary Sector</label>
            <label><input type="radio" name="q4" value="c"> None of these</label>
        </div>

        <button onclick="checkQuiz()">Submit Answers</button>
        <div id="result"></div>

    </div>
</section>

<footer>
    <h3>🌱 CommerceEdu</h3>
    <p>Learn Economics. Understand Business. Build Your Future.</p>
    <p>Educational Website | Class 11 Commerce</p>
</footer>

<script>
function checkQuiz() {
    const answers = {
        q1: "b",
        q2: "c",
        q3: "a",
        q4: "b"
    };

    let score = 0;

    for (let q in answers) {
        const selected = document.querySelector(
            'input[name="' + q + '"]:checked'
        );

        if (selected && selected.value === answers[q]) {
            score++;
        }
    }

    document.getElementById("result").innerHTML =
        "Your Score: " + score + "/4 🎉" +
        (score === 4 ? "<br>Excellent work!" :
        "<br>Keep learning and try again!");
}
</script>

</body>
</html>
