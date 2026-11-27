
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #f7f9fc;
    color: #172b3a;
    line-height: 1.7;
}

header {
    background: #102d26;
    padding: 18px 8%;
    position: sticky;
    top: 0;
    z-index: 100;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

nav h2 {
    color: white;
    font-size: 28px;
}

nav h2 span {
    color: #70d6a2;
}

.nav-links {
    display: flex;
    gap: 22px;
    flex-wrap: wrap;
}

.nav-links a {
    color: white;
    text-decoration: none;
    font-size: 14px;
}

.nav-links a:hover {
    color: #70d6a2;
}

.hero {
    min-height: 500px;
    display: flex;
    align-items: center;
    padding: 70px 10%;
    color: white;
    background: linear-gradient(110deg,
        rgba(8,35,27,.96),
        rgba(8,35,27,.65)),
        url("https://images.unsplash.com/photo-1500382017468-9049fed747ef?w=1600")
        center/cover;
}

.hero-content {
    max-width: 650px;
}

.tag, .subtitle {
    color: #279b69;
    font-weight: bold;
    letter-spacing: 2px;
    font-size: 13px;
}

.hero h1 {
    font-size: clamp(40px, 6vw, 65px);
    line-height: 1.15;
    margin: 20px 0;
}

.hero h1 span {
    color: #70d6a2;
}

.hero p {
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    background: #62cb94;
    color: #102d26;
    padding: 12px 25px;
    border-radius: 7px;
    text-decoration: none;
    font-weight: bold;
}

.section {
    padding: 75px 10%;
    text-align: center;
}

.section h2 {
    font-size: 34px;
    margin: 10px 0 20px;
}

.description {
    max-width: 750px;
    margin: auto;
    color: #62717d;
}

.info-box {
    background: white;
    padding: 30px;
    border-radius: 12px;
    margin-top: 30px;
    box-shadow: 0 5px 20px #102d2610;
    text-align: left;
    border-left: 5px solid #37aa75;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-top: 35px;
}

.activity-card {
    background: white;
    padding: 30px 20px;
    border-radius: 12px;
    box-shadow: 0 5px 20px #102d2610;
    transition: .3s;
}

.activity-card:hover {
    transform: translateY(-7px);
}

.emoji {
    font-size: 42px;
    margin-bottom: 12px;
}

.activity-card h3 {
    margin-bottom: 10px;
}

.activity-card p {
    color: #65747e;
    font-size: 14px;
}

.activities {
    background: #eef6f0;
}

.importance-list {
    max-width: 650px;
    margin: 25px auto;
    text-align: left;
    background: white;
    padding: 25px;
    border-radius: 12px;
}

.importance-list p {
    padding: 8px;
}

.example-card {
    background: #102d26;
    color: white;
    padding: 25px;
    border-radius: 12px;
}

.challenge {
    border-left-color: #d59a42;
}

.quiz-section {
    background: #eef6f0;
}

.quiz-box {
    max-width: 600px;
    background: white;
    padding: 30px;
    margin: 30px auto;
    border-radius: 15px;
    box-shadow: 0 5px 20px #102d2610;
}

#options button {
    display: block;
    width: 100%;
    margin: 12px 0;
    padding: 13px;
    border: 1px solid #dce5df;
    border-radius: 7px;
    background: #f7faf8;
    cursor: pointer;
    font-size: 15px;
}

#options button:hover {
    background: #dff4e7;
}

#options button:disabled {
    cursor: default;
}

#nextBtn {
    background: #176b48;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 7px;
    cursor: pointer;
    margin-top: 15px;
}

#feedback {
    margin-top: 15px;
    font-weight: bold;
}

footer {
    background: #102d26;
    color: white;
    text-align: center;
    padding: 40px 15px;
}

footer h2 {
    color: #70d6a2;
}

@media(max-width: 800px) {
    .grid {
        grid-template-columns: repeat(2, 1fr);
    }

    nav {
        justify-content: center;
    }

    .nav-links {
        justify-content: center;
    }
}

@media(max-width: 550px) {
    .grid {
        grid-template-columns: 1fr;
    }

    .section {
        padding: 55px 6%;
    }

    .hero {
        padding: 65px 7%;
    }

    .section h2 {
        font-size: 27px;
    }
}
