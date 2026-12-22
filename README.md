<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f4f3ef">
<title>E Saiprasad Dora | Developer Portfolio</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono&family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --paper: #f4f3ef;
  --ink: #171916;
  --muted: #777b73;
  --line: #dedfd8;
  --green: #b8f36b;
  --dark: #20241f;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--paper);
  color: var(--ink);
  font-family: "DM Sans", sans-serif;
  line-height: 1.65;
}

a {
  color: inherit;
  text-decoration: none;
}

.shell {
  width: min(1160px, calc(100% - 48px));
  margin: auto;
}

/* NAVIGATION */

.topbar {
  height: 76px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--line);
}

.brand {
  font: 800 1rem "Manrope", sans-serif;
  letter-spacing: -2px;
}

.brand span {
  color: #658b39;
}

.nav {
  display: flex;
  align-items: center;
  gap: 30px;
}

.nav a {
  font-size: .83rem;
  color: #656a61;
}

.nav a:hover {
  color: var(--ink);
}

.nav .contact-link {
  border: 1px solid #bfc2b8;
  padding: 9px 15px;
}

/* HERO */

.hero {
  min-height: 660px;
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  align-items: center;
  gap: 60px;
  padding: 90px 0;
}

.eyebrow {
  font: 500 .72rem "DM Mono", monospace;
  letter-spacing: .11em;
  text-transform: uppercase;
  color: #68745b;
}

h1 {
  font: 700 clamp(3.6rem, 7.5vw, 6.6rem)/.99 "Manrope", sans-serif;
  letter-spacing: -.085em;
  margin: 27px 0;
}

h1 em {
  font-family: Georgia, serif;
  font-weight: 500;
}

.role {
  font: 500 1rem "DM Mono", monospace;
  color: #52762d;
  min-height: 28px;
  margin-bottom: 17px;
}

.intro {
  max-width: 560px;
  color: #686d64;
  font-size: 1.05rem;
  line-height: 1.85;
}

.actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 32px;
}

.button {
  display: inline-block;
  padding: 13px 19px;
  border: 1px solid var(--ink);
  font-size: .84rem;
  font-weight: 600;
  transition: .2s;
}

.button.primary {
  background: var(--ink);
  color: white;
}

.button:hover {
  transform: translateY(-3px);
  box-shadow: 5px 5px 0 var(--green);
}

/* PROFILE IMAGE */

.hero-side {
  position: relative;
  justify-self: end;
  width: min(100%, 390px);
}

.portrait-frame {
  height: 470px;
  background: #dfe2d7;
  overflow: hidden;
}

.portrait-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.portrait-note {
  position: absolute;
  bottom: -18px;
  left: -35px;
  background: var(--green);
  padding: 13px 17px;
  font: 500 .7rem "DM Mono", monospace;
}

/* SECTIONS */

.section {
  padding: 105px 0;
  border-top: 1px solid var(--line);
}

.section-head {
  display: grid;
  grid-template-columns: 190px 1fr;
  gap: 30px;
  margin-bottom: 46px;
}

.section-no {
  font: 500 .72rem "DM Mono", monospace;
  color: #7c8376;
}

h2 {
  font: 700 clamp(2.2rem, 4.2vw, 3.7rem)/1.05 "Manrope", sans-serif;
  letter-spacing: -.07em;
}

.section-desc {
  color: var(--muted);
  max-width: 590px;
  margin-top: 13px;
}

/* ABOUT */

.about-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
}

.about-copy {
  font-size: 1.08rem;
  line-height: 1.9;
  color: #555b51;
}

.facts {
  border-top: 1px solid var(--line);
}

.fact {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 15px 0;
  border-bottom: 1px solid var(--line);
  font-size: .88rem;
}

.fact span:first-child {
  color: var(--muted);
}

/* SKILLS */

.skill-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
}

.subhead {
  font: 600 .76rem "DM Mono", monospace;
  letter-spacing: .09em;
  text-transform: uppercase;
  color: #747b6c;
  margin-bottom: 25px;
}

.skill-row {
  margin-bottom: 23px;
}

.skill-meta {
  display: flex;
  justify-content: space-between;
  font-size: .88rem;
  margin-bottom: 8px;
}

.track {
  height: 3px;
  background: #dedfd8;
}

.track i {
  display: block;
  height: 100%;
  background: #779d4b;
  width: var(--level);
}

.tech-list {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
}

.tech {
  border: 1px solid #d5d8ce;
  padding: 9px 12px;
  font-size: .8rem;
  background: #f8f8f4;
}

/* AI TOOLS */

.tools-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  border-top: 1px solid var(--line);
  border-left: 1px solid var(--line);
}

.tool {
  min-height: 150px;
  padding: 23px;
  border-right: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  transition: background .2s;
}

.tool:hover {
  background: #e9eee1;
}

.tool small {
  font: .67rem "DM Mono", monospace;
  color: #899080;
}

.tool h3 {
  font: 650 1.08rem "Manrope", sans-serif;
  margin: 17px 0 5px;
}

.tool p {
  font-size: .82rem;
  color: #777d72;
}

/* PROJECTS */

.projects {
  display: grid;
  grid-template-columns: 1fr 1fr;
  border-top: 1px solid var(--line);
}

.project {
  padding: 28px 30px 31px 0;
  border-bottom: 1px solid var(--line);
  min-height: 235px;
}

.project:nth-child(even) {
  padding-left: 30px;
  border-left: 1px solid var(--line);
}

.project-top {
  display: flex;
  justify-content: space-between;
  color: #899080;
  font: .68rem "DM Mono", monospace;
}

.project h3 {
  font: 700 1.45rem "Manrope", sans-serif;
  margin: 24px 0 9px;
}

.project p {
  font-size: .88rem;
  color: #70766c;
}

.tags {
  display: flex;
  gap: 7px;
  flex-wrap: wrap;
  margin-top: 17px;
}

.tags span {
  font: .64rem "DM Mono", monospace;
  padding: 5px 8px;
  background: #e8eadf;
  color: #56634a;
}

.project a {
  display: inline-block;
  margin-top: 17px;
  font-size: .8rem;
  font-weight: 600;
  border-bottom: 1px solid #8c9c7a;
}

/* CONTACT */

.contact-section {
  background: var(--dark);
  color: #f5f5ef;
  padding: 90px 0;
}

.contact-inner {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 40px;
  align-items: end;
}

.contact-section h2 {
  font-size: clamp(2.8rem, 6vw, 5.2rem);
  margin-top: 23px;
}

.contact-section p {
  color: #b3b9ae;
  margin-top: 17px;
}

.contact-section .button {
  border-color: #e7ebdf;
  color: white;
}

.contact-section .button.primary {
  background: var(--green);
  color: #1c2417;
  border-color: var(--green);
}

/* FOOTER */

footer {
  background: var(--dark);
  color: #9ba397;
  border-top: 1px solid #3a4038;
  padding: 22px 0;
  font: .68rem "DM Mono", monospace;
}

.footer-inner {
  display: flex;
  justify-content: space-between;
}

/* MOBILE */

@media(max-width:760px) {
  .hero {
    grid-template-columns: 1fr;
    gap: 55px;
    padding: 72px 0;
  }

  .hero-side {
    justify-self: center;
    width: 80%;
  }

  .section-head {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .about-layout,
  .skill-layout {
    grid-template-columns: 1fr;
    gap: 35px;
  }

  .tools-grid {
    grid-template-columns: 1fr 1fr;
  }

  .projects {
    grid-template-columns: 1fr;
  }

  .project,
  .project:nth-child(even) {
    padding: 25px 0;
    border-left: 0;
  }

  .contact-inner {
    grid-template-columns: 1fr;
  }
}

@media(max-width:420px) {
  .tools-grid {
    grid-template-columns: 1fr;
  }

  .footer-inner {
    flex-direction: column;
    gap: 10px;
  }
}
</style>
</head>

<body>

<header class="shell topbar">
  <a class="brand" href="#home">SAI<span>.</span></a>

  <nav class="nav">
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#tools">AI Toolkit</a>
    <a href="#projects">Projects</a>
    <a class="contact-link" href="#contact">Get in touch ↗</a>
  </nav>
</header>

<main>

<section class="shell hero" id="home">

  <div>
    <div class="eyebrow">Computer Science · Developer Portfolio</div>

    <h1>E Saiprasad<br><em>Dora.</em></h1>

    <div class="role" id="role">B.Tech CSE Student</div>

    <p class="intro">
      I'm a computer science student interested in building useful software,
      exploring how technology works, and turning ideas into practical projects.
      Currently learning, experimenting and improving one build at a time.
    </p>

    <div class="actions">
      <a class="button primary" href="#projects">Explore my work ↘</a>
      <a class="button" href="https://github.com/dorasaiprasad77-oss">GitHub ↗</a>
      <a class="button" href="https://www.linkedin.com/in/e-saiprasad-dora-6131a2330">LinkedIn ↗</a>
    </div>
  </div>

  <div class="hero-side">
    <div class="portrait-frame">
      <img src="https://avatars.githubusercontent.com/u/229964646?v=4"
           alt="E Saiprasad Dora">
    </div>
    <div class="portrait-note">BERHAMPUR, ODISHA · INDIA</div>
  </div>

</section>

<section class="section" id="about">
<div class="shell">

  <div class="section-head">
    <div class="section-no">01 / ABOUT</div>
    <div>
      <h2>A little about<br>what I do.</h2>
      <p class="section-desc">
        Curiosity first. Then research, code, testing and iteration.
      </p>
    </div>
  </div>

  <div class="about-layout">
    <p class="about-copy">
      I'm a <strong>Computer Science Engineering student</strong>
      who enjoys understanding how systems work beneath the surface.
      I explore programming, web development and AI-assisted workflows
      through hands-on projects.
    </p>

    <div class="facts">
      <div class="fact"><span>Education</span><span>B.Tech · Computer Science</span></div>
      <div class="fact"><span>Institution</span><span>NIST University</span></div>
      <div class="fact"><span>Focus areas</span><span>Development · AI · Security</span></div>
      <div class="fact"><span>Based in</span><span>Odisha, India</span></div>
    </div>
  </div>

</div>
</section>

<section class="section" id="skills">
<div class="shell">

  <div class="section-head">
    <div class="section-no">02 / CAPABILITIES</div>
    <div>
      <h2>Tools of the<br>trade.</h2>
      <p class="section-desc">Languages and technologies I work with.</p>
    </div>
  </div>

  <div class="skill-layout">
    <div>
      <div class="subhead">Programming languages</div>

      <div id="languages"></div>
    </div>

    <div>
      <div class="subhead">Technologies & workflow</div>
      <div class="tech-list" id="stack"></div>
    </div>
  </div>

</div>
</section>

<section class="section" id="tools">
<div class="shell">

  <div class="section-head">
    <div class="section-no">03 / WORKFLOW</div>
    <div>
      <h2>My AI<br>toolkit.</h2>
    </div>
  </div>

  <div class="tools-grid" id="ai-tools"></div>

</div>
</section>

<section class="section" id="projects">
<div class="shell">

  <div class="section-head">
    <div class="section-no">04 / SELECTED WORK</div>
    <div>
      <h2>Things I've<br>been building.</h2>
    </div>
  </div>

  <div class="projects" id="projects-list"></div>

</div>
</section>

<section class="contact-section" id="contact">
<div class="shell contact-inner">

  <div>
    <div class="eyebrow">05 / CONTACT</div>
    <h2>Have a project<br>in mind?</h2>
    <p>Open to internships, collaborations and conversations about technology.</p>
  </div>

  <div class="actions">
    <a class="button primary"
       href="https://www.linkedin.com/in/e-saiprasad-dora-6131a2330">
       Connect on LinkedIn ↗
    </a>

    <a class="button"
       href="https://github.com/dorasaiprasad77-oss?tab=repositories">
       Browse repositories ↗
    </a>
  </div>

</div>
</section>

</main>

<footer>
<div class="shell footer-inner">
  <span>© <span id="year"></span> E Saiprasad Dora</span>
  <span>DESIGNED WITH INTENTION · BUILT WITH CODE</span>
</div>
</footer>

<script>
const roles = [
  "B.Tech CSE Student",
  "Web Developer",
  "AI Project Builder",
  "Problem Solver"
];

const languages = [
  ["Python",80],
  ["Java",70],
  ["C++",75],
  ["JavaScript",72],
  ["HTML & CSS",88],
  ["C",70]
];

const stack = [
  "React","Tailwind CSS","Node.js",
  "Git","GitHub","Figma","VS Code","DSA","OOP"
];

const aiTools = [
  ["01","Claude","Coding support and debugging"],
  ["02","ChatGPT","Brainstorming and explanations"],
  ["03","GitHub Copilot","AI-assisted programming"],
  ["04","Gemini","Research and prototyping"],
  ["05","AI Image Tools","Visual exploration"],
  ["06","Prompt Engineering","Writing precise AI instructions"]
];

const projects = [
  ["01","AgroVision","AI-based crop and species identification concept.",["Python","AI / ML"],"https://github.com/dorasaiprasad77-oss?tab=repositories"],
  ["02","PicAura","Image enhancement and processing tool.",["Python","Image Processing"],"https://github.com/dorasaiprasad77-oss?tab=repositories"],
  ["03","PassNest","Password manager project.",["Java","Security"],"https://github.com/dorasaiprasad77-oss?tab=repositories"],
  ["04","Jarvis AI","Voice assistant with basic utility features.",["Python","Speech"],"https://github.com/dorasaiprasad77-oss/jarves-ai-"],
  ["05","NIST 5G Dashboard","Dashboard for visualising 5G network information.",["Web","Dashboard"],"https://github.com/dorasaiprasad77-oss/nist-5g-dashboard-"],
  ["06","5G Camera Dashboard","Camera monitoring dashboard.",["Web","IoT"],"https://github.com/dorasaiprasad77-oss/5g-camera-dashbord"],
  ["07","Hotel Management","C++ hotel management project.",["C++","OOP"],"https://github.com/dorasaiprasad77-oss?tab=repositories"],
  ["08","Personal Portfolio","HTML, CSS and JavaScript portfolio.",["HTML","CSS","JavaScript"],"https://github.com/dorasaiprasad77-oss?tab=repositories"]
];

// Languages
languages.forEach(([name,level]) => {
  document.getElementById("languages").innerHTML += `
    <div class="skill-row">
      <div class="skill-meta">
        <span>${name}</span>
        <span>${level}%</span>
      </div>
      <div class="track">
        <i style="--level:${level}%"></i>
      </div>
    </div>
  `;
});

// Technologies
stack.forEach(name => {
  document.getElementById("stack").innerHTML +=
    `<span class="tech">${name}</span>`;
});

// AI tools
aiTools.forEach(([number,name,description]) => {
  document.getElementById("ai-tools").innerHTML += `
    <article class="tool">
      <small>TOOL / ${number}</small>
      <h3>${name}</h3>
      <p>${description}</p>
    </article>
  `;
});

// Projects
projects.forEach(([number,name,description,tags,url]) => {
  document.getElementById("projects-list").innerHTML += `
    <article class="project">
      <div class="project-top">
        <span>PROJECT / ${number}</span>
        <span>↗</span>
      </div>
      <h3>${name}</h3>
      <p>${description}</p>
      <div class="tags">
        ${tags.map(tag => `<span>${tag}</span>`).join("")}
      </div>
      <a href="${url}" target="_blank" rel="noopener">
        View repository ↗
      </a>
    </article>
  `;
});

// Typing animation
let roleIndex = 0;
let charIndex = 0;
let deleting = false;

function typeRole() {
  const current = roles[roleIndex];
  charIndex += deleting ? -1 : 1;

  document.getElementById("role").textContent =
    current.slice(0,charIndex) + "|";

  let delay = deleting ? 40 : 80;

  if (!deleting && charIndex === current.length) {
    deleting = true;
    delay = 1200;
  } else if (deleting && charIndex === 0) {
    deleting = false;
    roleIndex = (roleIndex + 1) % roles.length;
  }

  setTimeout(typeRole,delay);
}

if (!window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
  typeRole();
}

document.getElementById("year").textContent = new Date().getFullYear();
</script>

</body>
</html>
