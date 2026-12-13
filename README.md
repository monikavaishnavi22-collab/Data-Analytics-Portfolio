
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Monika Naga Vaishnavi | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --bg: #070b19;
    --purple: #a78bfa;
    --blue: #38bdf8;
    --white: #f8fafc;
    --muted: #aab5d0;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-snap-type: y mandatory;
}

body {
    font-family: 'Poppins', sans-serif;
    background: var(--bg);
    color: var(--white);
    overflow-x: hidden;
}

/* ANIMATED BACKGROUND */

body::before {
    content: "";
    position: fixed;
    width: 600px;
    height: 600px;
    background: #7138ff;
    filter: blur(180px);
    opacity: .16;
    top: -200px;
    left: -200px;
    animation: glow 9s infinite alternate;
    pointer-events: none;
    z-index: 0;
}

body::after {
    content: "";
    position: fixed;
    width: 500px;
    height: 500px;
    background: #0891b2;
    filter: blur(180px);
    opacity: .13;
    bottom: -200px;
    right: -150px;
    animation: glow 10s infinite alternate-reverse;
    pointer-events: none;
    z-index: 0;
}

@keyframes glow {
    from { transform: translate(0,0) scale(1); }
    to { transform: translate(100px,80px) scale(1.3); }
}

/* NAVIGATION */

nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 17px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(7,11,25,.78);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(255,255,255,.07);
    z-index: 1000;
}

.logo {
    font-family: 'Space Grotesk', sans-serif;
    font-size: 23px;
    font-weight: 700;
    background: linear-gradient(90deg,var(--purple),var(--blue));
    -webkit-background-clip: text;
    color: transparent;
}

.nav-links {
    display: flex;
    gap: 24px;
}

.nav-links a {
    color: #cbd5e1;
    font-size: 12px;
    text-decoration: none;
    transition: .3s;
}

.nav-links a:hover,
.nav-links a.active {
    color: var(--purple);
}

.menu {
    display: none;
    color: white;
    font-size: 25px;
    cursor: pointer;
}

/* SLIDES */

.slide {
    min-height: 100vh;
    width: 100%;
    scroll-snap-align: start;
    scroll-snap-stop: always;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 110px 10% 75px;
    position: relative;
    overflow: hidden;
    z-index: 1;
}

.slide:nth-child(even) {
    background: rgba(15,23,48,.45);
}

.container {
    width: 100%;
    max-width: 1150px;
    position: relative;
    z-index: 2;
}

.center {
    text-align: center;
}

.small-title {
    color: var(--blue);
    letter-spacing: 5px;
    font-size: 12px;
    font-weight: 600;
    text-transform: uppercase;
}

h1, h2, h3 {
    font-family: 'Space Grotesk', sans-serif;
}

.gradient {
    background: linear-gradient(100deg,#c4b5fd,#60a5fa,#22d3ee);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.heading {
    font-size: clamp(36px,5vw,57px);
    margin: 18px 0 25px;
}

p {
    color: var(--muted);
    font-size: 14px;
    line-height: 1.9;
}

.intro {
    font-size: clamp(34px,6.5vw,76px);
    line-height: 1.2;
    font-weight: 700;
    margin: 25px 0;
}

/* BUTTONS */

.btn {
    display: inline-block;
    padding: 13px 26px;
    margin: 25px 8px 0;
    color: white;
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
    border-radius: 40px;
    background: linear-gradient(100deg,#7655e8,#168acb);
    transition: .4s;
    box-shadow: 0 0 25px rgba(124,87,230,.2);
}

.btn:hover {
    transform: translateY(-6px) scale(1.04);
    box-shadow: 0 0 30px rgba(124,87,230,.55);
}

.btn-outline {
    background: transparent;
    border: 1px solid var(--purple);
}

/* FLOATING DECORATIONS */

.circle {
    position: absolute;
    border: 1px solid rgba(167,139,250,.3);
    border-radius: 50%;
    animation: float 6s ease-in-out infinite;
    pointer-events: none;
}

.c1 {
    height: 180px;
    width: 180px;
    top: 18%;
    right: 10%;
}

.c2 {
    height: 90px;
    width: 90px;
    bottom: 15%;
    left: 10%;
    animation-delay: 2s;
}

@keyframes float {
    0%,100% { transform: translateY(0) rotate(0); }
    50% { transform: translateY(-25px) rotate(25deg); }
}

/* REVEAL EFFECTS */

.reveal {
    opacity: 0;
    transform: translateY(55px);
    transition: opacity .9s ease, transform .9s ease;
}

.reveal.show {
    opacity: 1;
    transform: translateY(0);
}

.delay1 { transition-delay: .15s; }
.delay2 { transition-delay: .3s; }
.delay3 { transition-delay: .45s; }

/* CARDS */

.grid {
    display: grid;
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 22px;
    margin-top: 30px;
}

.card {
    background: linear-gradient(145deg,rgba(30,41,80,.85),rgba(13,22,45,.9));
    border: 1px solid rgba(167,139,250,.2);
    padding: 26px;
    border-radius: 20px;
    transition: .4s;
    position: relative;
    overflow: hidden;
}

.card::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    height: 2px;
    width: 100%;
    background: linear-gradient(90deg,var(--purple),var(--blue));
    transition: .5s;
}

.card:hover::before {
    left: 0;
}

.card:hover {
    transform: translateY(-9px);
    border-color: var(--purple);
    box-shadow: 0 15px 40px rgba(100,70,200,.15);
}

.card h3 {
    color: #c4b5fd;
    margin-bottom: 12px;
    font-size: 19px;
}

.card p {
    font-size: 13px;
}

.card .btn {
    margin-left: 0;
}

/* SKILLS */

.skill-list {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
    margin: 18px 0 28px;
}

.skill {
    padding: 13px 23px;
    background: rgba(35,48,85,.7);
    border: 1px solid rgba(96,165,250,.25);
    border-radius: 35px;
    font-size: 13px;
    transition: .3s;
}

.skill:hover {
    background: #704fe2;
    transform: scale(1.08);
}

/* CONTACT */

.contact-card {
    max-width: 700px;
    margin: 30px auto;
    padding: 35px;
    border-radius: 25px;
    background: rgba(28,39,75,.65);
    border: 1px solid rgba(167,139,250,.3);
}

/* SIDE NAVIGATION DOTS */

.dots {
    position: fixed;
    right: 28px;
    top: 50%;
    transform: translateY(-50%);
    z-index: 999;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

.dot {
    height: 9px;
    width: 9px;
    border-radius: 50%;
    background: #53617f;
    cursor: pointer;
    transition: .3s;
}

.dot.active {
    background: var(--purple);
    transform: scale(1.6);
    box-shadow: 0 0 12px var(--purple);
}

/* SLIDE COUNTER */

.counter {
    position: absolute;
    bottom: 28px;
    right: 8%;
    color: #7d8bad;
    font-size: 12px;
    letter-spacing: 2px;
}

/* PROGRESS BAR */

.progress {
    position: fixed;
    top: 0;
    left: 0;
    height: 3px;
    background: linear-gradient(90deg,var(--purple),var(--blue));
    width: 0%;
    z-index: 2000;
}

/* RESPONSIVE */

@media(max-width:800px) {
    .nav-links {
        display: none;
        position: absolute;
        top: 65px;
        right: 5%;
        padding: 20px;
        background: #111a34;
        border: 1px solid #354264;
        border-radius: 15px;
        flex-direction: column;
        gap: 18px;
    }

    .nav-links.open {
        display: flex;
    }

    .menu {
        display: block;
    }

    .grid {
        grid-template-columns: 1fr;
    }

    .slide {
        padding: 110px 7% 80px;
        min-height: 100svh;
    }

    .dots {
        right: 10px;
    }

    .circle {
        opacity: .3;
    }
}

@media(prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: .01ms !important;
        transition-duration: .01ms !important;
        scroll-behavior: auto !important;
    }
}
</style>
</head>

<body>

<div class="progress" id="progress"></div>

<!-- NAVIGATION -->

<nav>
    <div class="logo">MONIKA.</div>

    <div class="nav-links" id="navLinks">
        <a href="#home">Home</a>
        <a href="#career">Career</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#certificates">Certificates</a>
        <a href="#contact">Contact</a>
    </div>

    <div class="menu" onclick="toggleMenu()">☰</div>
</nav>

<!-- SLIDE DOTS -->

<div class="dots">
    <div class="dot active" onclick="goTo('home')"></div>
    <div class="dot" onclick="goTo('career')"></div>
    <div class="dot" onclick="goTo('about')"></div>
    <div class="dot" onclick="goTo('skills')"></div>
    <div class="dot" onclick="goTo('projects')"></div>
    <div class="dot" onclick="goTo('certificates')"></div>
    <div class="dot" onclick="goTo('contact')"></div>
</div>


<!-- SLIDE 1: INTRODUCTION -->

<section class="slide center" id="home">

    <div class="circle c1"></div>
    <div class="circle c2"></div>

    <div class="container">

        <div class="reveal">
            <span class="small-title">✦ A LITTLE INTRODUCTION ✦</span>
        </div>

        <div class="reveal delay1">
            <h1 class="intro">
                HELLO!<br>
                I AM <span class="gradient">MONIKA</span><br>
                NAGA VAISHNAVI.
            </h1>
        </div>

        <div class="reveal delay2">
            <p>
                Welcome to my creative space.<br>
                Explore my journey, skills, projects and passion for technology.
            </p>
        </div>

        <div class="reveal delay3">
            <a href="#career" class="btn">LET'S EXPLORE ↓</a>
        </div>

    </div>

    <div class="counter">01 / 07</div>
</section>


<!-- SLIDE 2: ASPIRING DATA ANALYST -->

<section class="slide center" id="career">

    <div class="circle c1"></div>

    <div class="container">

        <div class="reveal">
            <span class="small-title">✦ MY CAREER JOURNEY ✦</span>
        </div>

        <div class="reveal delay1">
            <h1 class="intro">
                ASPIRING<br>
                <span class="gradient">DATA ANALYST</span>
            </h1>
        </div>

        <div class="reveal delay2">
            <p>
                Passionate about exploring data, discovering patterns
                and transforming raw information into meaningful insights.
                <br><br>
                Learning. Analysing. Growing.
            </p>
        </div>

        <div class="reveal delay3">
            <a href="#about" class="btn">KNOW MORE ABOUT ME →</a>
            <a href="https://github.com/monikavaishnavi22-collab"
               target="_blank" class="btn btn-outline">VIEW GITHUB</a>
        </div>

    </div>

    <div class="counter">02 / 07</div>
</section>


<!-- SLIDE 3: ABOUT ME -->

<section class="slide" id="about">

    <div class="container reveal">

        <span class="small-title">01 — GET TO KNOW ME</span>

        <h2 class="heading">
            ABOUT <span class="gradient">ME</span>
        </h2>

        <p>
            I am Monika Naga Vaishnavi, currently pursuing my
            B.Tech final year in Computer Science and Engineering
            (Data Science) at Swarnandhra College of Engineering
            and Technology.
            <br><br>
            I am interested in Data Analytics, data visualization
            and technology. I enjoy learning new tools, working
            with datasets and developing analytical skills.
            My goal is to start my professional career as a
            Data Analyst and continuously improve my knowledge.
        </p>

        <div class="grid">

            <div class="card">
                <h3>🎓 Education</h3>
                <p>
                    B.Tech – CSE (Data Science)<br>
                    Swarnandhra College of Engineering and Technology<br>
                    Final Year
                </p>
            </div>

            <div class="card">
                <h3>🎯 Career Objective</h3>
                <p>
                    To begin my career in Data Analytics,
                    apply my technical knowledge and contribute
                    to data-driven business decisions.
                </p>
            </div>

            <div class="card">
                <h3>💡 Interests</h3>
                <p>
                    Data Analytics<br>
                    Data Visualization<br>
                    Problem Solving<br>
                    Learning New Technologies
                </p>
            </div>

            <div class="card">
                <h3>🌟 Strengths</h3>
                <p>
                    Quick Learner<br>
                    Adaptability<br>
                    Analytical Thinking<br>
                    Communication
                </p>
            </div>

        </div>

    </div>

    <div class="counter">03 / 07</div>
</section>


<!-- SLIDE 4: SKILLS -->

<section class="slide" id="skills">

    <div class="container reveal">

        <span class="small-title">02 — WHAT I WORK WITH</span>

        <h2 class="heading">
            MY <span class="gradient">TECHNICAL SKILLS</span>
        </h2>

        <p>
            Tools and technologies I have learned and am developing
            through practical learning.
        </p>

        <br>

        <h3>Programming Languages</h3>

        <div class="skill-list">
            <span class="skill">Python</span>
            <span class="skill">SQL</span>
            <span class="skill">Java</span>
            <span class="skill">C</span>
        </div>

        <h3>Data Analytics & Visualization</h3>

        <div class="skill-list">
            <span class="skill">Power BI</span>
            <span class="skill">MS Excel</span>
            <span class="skill">Data Visualization</span>
        </div>

        <h3>Professional Skills</h3>

        <div class="skill-list">
            <span class="skill">Problem Solving</span>
            <span class="skill">Communication</span>
            <span class="skill">Analytical Thinking</span>
            <span class="skill">Teamwork</span>
        </div>

    </div>

    <div class="counter">04 / 07</div>
</section>


<!-- SLIDE 5: PROJECTS -->

<section class="slide" id="projects">

    <div class="container reveal">

        <span class="small-title">03 — MY PRACTICAL WORK</span>

        <h2 class="heading">
            MY <span class="gradient">PROJECTS</span>
        </h2>

        <p>
            A selection of my data analytics and visualization work.
        </p>

        <div class="grid">

            <div class="card">
                <h3>📊 Uber Data Analysis Dashboard</h3>
                <p>
                    A data analytics dashboard project focused on
                    exploring ride-related data, visualizing trends
                    and presenting insights.
                </p>

                <a href="https://github.com/monikavaishnavi22-collab/Uber-Data-Analysis-Dashboard"
                   target="_blank" class="btn">VIEW PROJECT ↗</a>
            </div>

            <div class="card">
                <h3>🍽️ Food Case Analysis</h3>
                <p>
                    A data analysis case study involving data exploration
                    and interpretation to understand patterns.
                </p>

                <a href="https://github.com/sushmacse/Food-Case-Analysis"
                   target="_blank" class="btn">VIEW PROJECT ↗</a>
            </div>

            <div class="card">
                <h3>📈 Central Tendency Case Study</h3>
                <p>
                    A statistical case study exploring measures
                    such as mean, median and mode to understand datasets.
                </p>

                <a href="https://github.com/monikavaishnavi22-collab"
                   target="_blank" class="btn">VIEW GITHUB ↗</a>
            </div>

            <div class="card">
                <h3>🚀 More Projects Coming Soon</h3>
                <p>
                    Continuously learning, experimenting and building
                    new projects in Data Science and Analytics.
                </p>

                <a href="https://github.com/monikavaishnavi22-collab"
                   target="_blank" class="btn">EXPLORE GITHUB ↗</a>
            </div>

        </div>

    </div>

    <div class="counter">05 / 07</div>
</section>


<!-- SLIDE 6: CERTIFICATIONS -->

<section class="slide" id="certificates">

    <div class="container reveal">

        <span class="small-title">04 — MY ACHIEVEMENTS</span>

        <h2 class="heading">
            CERTIFICATIONS & <span class="gradient">LEARNING</span>
        </h2>

        <div class="grid">

            <div class="card">
                <h3>🏆 Tata</h3>
                <p>
                    Data Visualization Virtual Experience.
                </p>
            </div>

            <div class="card">
                <h3>💻 Infosys Springboard</h3>
                <p>
                    Online learning and professional development.
                </p>
            </div>

            <div class="card">
                <h3>📚 NPTEL</h3>
                <p>
                    Privacy and Security in Online Social Media.
                </p>
            </div>

            <div class="card">
                <h3>☁️ AWS</h3>
                <p>
                    Workshop participation.
                </p>
            </div>

        </div>

        <p style="margin-top:25px;">
            Always learning and exploring new opportunities
            to expand my technical knowledge.
        </p>

    </div>

    <div class="counter">06 / 07</div>
</section>


<!-- SLIDE 7: CONTACT -->

<section class="slide center" id="contact">

    <div class="circle c1"></div>

    <div class="container reveal">

        <span class="small-title">05 — LET'S CONNECT</span>

        <h1 class="intro">
            LET'S BUILD<br>
            <span class="gradient">SOMETHING GREAT!</span>
        </h1>

        <p>
            I am open to learning opportunities, internships
            and entry-level Data Analyst opportunities.
            <br>
            Let's connect and grow together!
        </p>

        <div class="contact-card">

            <h3>📧 Email Me</h3>

            <p>
                <a href="mailto:monikavaishnavi22@gmail.com"
                   style="color:#c4b5fd;text-decoration:none;">
                    monikavaishnavi22@gmail.com
                </a>
            </p>

            <br>

            <h3>🌐 Professional Profiles</h3>

            <a href="https://www.linkedin.com/in/guggilapu-monika-naga-vaishnavi-1bb2b2358"
               target="_blank" class="btn">LINKEDIN ↗</a>

            <a href="https://github.com/monikavaishnavi22-collab"
               target="_blank" class="btn">GITHUB ↗</a>

            <br><br>

            <a href="mailto:monikavaishnavi22@gmail.com"
               class="btn btn-outline">CONTACT ME ✉</a>

        </div>

        <h2 class="gradient" style="margin-top:35px;">
            THANK YOU!
        </h2>

        <p>© 2026 Monika Naga Vaishnavi | Personal Portfolio</p>

    </div>

    <div class="counter">07 / 07</div>
</section>


<script>

/* MOBILE MENU */

function toggleMenu() {
    document.getElementById("navLinks").classList.toggle("open");
}

/* NAVIGATION */

function goTo(id) {
    document.getElementById(id).scrollIntoView({
        behavior: "smooth"
    });
}

/* CLOSE MOBILE MENU */

document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
        document.getElementById("navLinks").classList.remove("open");
    });
});

/* ANIMATION ON SCROLL */

const observer = new IntersectionObserver(entries => {

    entries.forEach(entry => {

        if(entry.isIntersecting) {
            entry.target.classList.add("show");
        }

    });

}, {
    threshold: 0.2
});

document.querySelectorAll(".reveal").forEach(element => {
    observer.observe(element);
});

/* ACTIVE SLIDE DOTS AND NAVIGATION */

const sections = document.querySelectorAll(".slide");
const dots = document.querySelectorAll(".dot");
const navLinks = document.querySelectorAll(".nav-links a");

const slideObserver = new IntersectionObserver(entries => {

    entries.forEach(entry => {

        if(entry.isIntersecting) {

            const index = Array.from(sections).indexOf(entry.target);

            dots.forEach(dot => dot.classList.remove("active"));
            if(dots[index]) dots[index].classList.add("active");

            navLinks.forEach(link => {
                link.classList.toggle(
                    "active",
                    link.getAttribute("href") === "#" + entry.target.id
                );
            });
        }

    });

}, {
    threshold: 0.55
});

sections.forEach(section => slideObserver.observe(section));

/* TOP PROGRESS BAR */

window.addEventListener("scroll", () => {

    const scrollTop = window.scrollY;
    const scrollHeight =
        document.documentElement.scrollHeight - window.innerHeight;

    const progress = scrollHeight > 0
        ? (scrollTop / scrollHeight) * 100
        : 0;

    document.getElementById("progress").style.width = progress + "%";

});

/* KEYBOARD NAVIGATION */

document.addEventListener("keydown", event => {

    const current = Array.from(sections).findIndex(section => {
        const rect = section.getBoundingClientRect();
        return rect.top >= -100 && rect.top < window.innerHeight / 2;
    });

    if(event.key === "ArrowDown" && current < sections.length - 1) {
        sections[current + 1].scrollIntoView({behavior:"smooth"});
    }

    if(event.key === "ArrowUp" && current > 0) {
        sections[current - 1].scrollIntoView({behavior:"smooth"});
    }

});

</script>

</body>
</html>

