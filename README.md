<!--
  Profile README for github.com/Barathvenkatesh
  Repository: Barathvenkatesh/Barathvenkatesh
-->

<div align="center">
  <img src="assets/header.svg" alt="Barath Venkatesh — Software Developer" width="100%" />
</div>

<div align="center">
  <br />
  <img src="assets/typing.svg" alt="Designing software that feels considered." width="72%" />
  <br /><br />
  <a href="https://github.com/Barathvenkatesh?tab=followers"><img src="https://img.shields.io/github/followers/Barathvenkatesh?style=flat-square&label=Followers&color=d7b46a&labelColor=141a22&logo=github&logoColor=f5f1e8" alt="Followers" /></a>
  &nbsp;
  <img src="https://komarev.com/ghpvc/?username=Barathvenkatesh&style=flat-square&label=Profile+Views&color=8a6a2f&labelColor=141a22" alt="Profile views" />
  &nbsp;
  <img src="https://img.shields.io/badge/Based%20in-India-141a22?style=flat-square&labelColor=141a22&color=d7b46a" alt="Based in India" />
  &nbsp;
  <img src="https://img.shields.io/badge/Open%20to-Collaboration%20%26%20Hackathons-141a22?style=flat-square&labelColor=141a22&color=d7b46a" alt="Open to collaboration" />
</div>

<br />

<div align="center">
  <sub><a href="#about">About</a> &nbsp;·&nbsp; <a href="#selected-work">Selected Work</a> &nbsp;·&nbsp; <a href="#toolkit">Toolkit</a> &nbsp;·&nbsp; <a href="#signals">Signals</a> &nbsp;·&nbsp; <a href="#contact">Contact</a></sub>
</div>

<br />

---

<a id="about"></a>

## ◈ About

I'm **Barath Venkatesh**, a Python-first developer from India focused on building web products that are reliable, clear, and genuinely useful.

My work sits at the intersection of **backend logic**, **real-time interaction**, and **thoughtful interfaces**. I enjoy taking an idea from a rough sketch to a working product — the kind of work where engineering decisions and user experience both matter.

**The path so far**

- **Foundations.** Started with Python fundamentals — logic, data structures, file handling — learning to value correctness before cleverness.
- **Product thinking.** Moved into web development with Flask and Socket.IO, building a collaborative whiteboard where people draw together in real time.
- **Pressure-tested.** Built for **Smart India Hackathon (SIH-26033)**, where the real lesson was shipping something meaningful under constraints.
- **Now.** Deepening my craft in backend systems, databases, and deployment while building in public.

<br />

<table>
  <tr>
    <td width="160"><b>Focus</b></td>
    <td>Full-stack development · Real-time systems · Clean backend design</td>
  </tr>
  <tr>
    <td><b>Strength</b></td>
    <td>Turning ambiguous ideas into working, demo-ready products</td>
  </tr>
  <tr>
    <td><b>Background</b></td>
    <td>Computer science foundations, self-directed projects, hackathon builds</td>
  </tr>
  <tr>
    <td><b>Currently</b></td>
    <td>Exploring web architecture, PostgreSQL, Docker, and better deployment workflows</td>
  </tr>
</table>

<br />

> *I believe good software is not just functional — it is composed with intent.*

---

## ◈ Principles

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Clarity over noise</h3>
      <p>Readable code, simple interfaces, and decisions that are easy to understand and maintain.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Build, then refine</h3>
      <p>Ship a real version early, learn from it, and improve with purpose instead of over-engineering.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Craft in the details</h3>
      <p>The small touches — naming, flow, feedback, edge cases — are what make a product feel trustworthy.</p>
    </td>
  </tr>
</table>

---

<a id="selected-work"></a>

## ◈ Selected Work

### 01 — Collaborative Whiteboard
<p><sub>REAL-TIME WEB APPLICATION &nbsp;·&nbsp; FLASK · SOCKET.IO · CANVAS</sub></p>

<img src="assets/whiteboard-preview.svg" alt="Collaborative Whiteboard preview" width="100%" />

A multi-user drawing space where teams can sketch on the same canvas in real time. Built to feel immediate, shared, and smooth — the kind of tool that makes collaboration visible.

<table>
  <tr>
    <td width="160"><b>The challenge</b></td>
    <td>Synchronizing live drawing state across multiple users without losing the sense of speed and presence.</td>
  </tr>
  <tr>
    <td><b>What I built</b></td>
    <td>Shared rooms via URL, live strokes and cursors, color identity, eraser/undo, PNG export, and a responsive dark interface.</td>
  </tr>
  <tr>
    <td><b>What it shows</b></td>
    <td>Comfort with event-driven systems, state management, and polishing a product beyond "it works."</td>
  </tr>
</table>

<p>
  <a href="https://github.com/Barathvenkatesh/collaborative-whiteboard"><img src="https://img.shields.io/badge/View_Repository-141a22?style=for-the-badge&logo=github&logoColor=d7b46a" alt="View repository" /></a>
</p>

<br />

### 02 — SIH-26033
<p><sub>SMART INDIA HACKATHON &nbsp;·&nbsp; TEAM BUILD · PROBLEM SOLVING</sub></p>

A hackathon project built under real time pressure, focused on turning a problem statement into a practical solution. It sharpened how I scope, prioritize, and deliver as part of a team.

<p>
  <a href="https://github.com/Barathvenkatesh/SIH-26033"><img src="https://img.shields.io/badge/View_Repository-141a22?style=for-the-badge&logo=github&logoColor=d7b46a" alt="View SIH repository" /></a>
</p>

<br />

### 03 — Simple Web Server
<p><sub>PYTHON &nbsp;·&nbsp; NETWORKING FUNDAMENTALS</sub></p>

A lightweight Python web server built to understand what happens beneath frameworks — requests, responses, and the basics that power the web.

<p>
  <a href="https://github.com/Barathvenkatesh/simplewebserver"><img src="https://img.shields.io/badge/View_Repository-141a22?style=for-the-badge&logo=github&logoColor=d7b46a" alt="View simplewebserver repository" /></a>
</p>

<br />

<details>
<summary><b>Foundation note — the prime-number checker</b></summary>
<br />
A small Python program that checks primality with a clean <code>√n</code> approach. Simple, but it represents the habit I still keep: make it correct, then make it better.

```python
def is_prime(n: int) -> bool:
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    for i in range(3, int(n ** 0.5) + 1, 2):
        if n % i == 0:
            return False
    return True
```
</details>

---

<a id="toolkit"></a>

## ◈ Toolkit

<div align="center">

**Core**

<p>
  <img src="https://img.shields.io/badge/Python-141a22?style=for-the-badge&logo=python&logoColor=d7b46a" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-141a22?style=for-the-badge&logo=javascript&logoColor=d7b46a" alt="JavaScript" />
  <img src="https://img.shields.io/badge/SQL-141a22?style=for-the-badge&logo=sqlite&logoColor=d7b46a" alt="SQL" />
</p>

**Web & Backend**

<p>
  <img src="https://img.shields.io/badge/Flask-141a22?style=for-the-badge&logo=flask&logoColor=d7b46a" alt="Flask" />
  <img src="https://img.shields.io/badge/Socket.IO-141a22?style=for-the-badge&logo=socketdotio&logoColor=d7b46a" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/HTML5-141a22?style=for-the-badge&logo=html5&logoColor=d7b46a" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-141a22?style=for-the-badge&logo=css3&logoColor=d7b46a" alt="CSS3" />
</p>

**Tools & Workflow**

<p>
  <img src="https://img.shields.io/badge/Git-141a22?style=for-the-badge&logo=git&logoColor=d7b46a" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-141a22?style=for-the-badge&logo=githubactions&logoColor=d7b46a" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/VS_Code-141a22?style=for-the-badge&logo=visualstudiocode&logoColor=d7b46a" alt="VS Code" />
</p>

<sub>Currently exploring: React · PostgreSQL · Docker · deployment workflows</sub>

</div>

---

<a id="signals"></a>

## ◈ Signals

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Barathvenkatesh&show_icons=true&hide_border=true&include_all_commits=true&rank_icon=github&title_color=d7b46a&icon_color=d7b46a&text_color=c9d1d9&bg_color=0d1117&ring_color=d7b46a" alt="GitHub stats" height="170" />
  &nbsp;&nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Barathvenkatesh&layout=compact&hide_border=true&langs_count=8&title_color=d7b46a&text_color=c9d1d9&bg_color=0d1117" alt="Top languages" height="170" />
</div>

<br />

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Barathvenkatesh&hide_border=true&background=0D1117&ring=D7B46A&fire=D7B46A&currStreakLabel=D7B46A&sideLabels=C9D1D9&currStreakNum=F5F1E8&sideNums=F5F1E8&dates=8B949E" alt="GitHub streak" width="700" />
</div>

<br />

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Barathvenkatesh&bg_color=0d1117&color=c9d1d9&line=d7b46a&point=f5f1e8&area=true&area_color=d7b46a&hide_border=true&custom_title=Contribution%20Activity" alt="Contribution activity graph" width="100%" />
</div>

<br />

<div align="center">
  <img src="assets/snake.svg" alt="Contribution snake" width="100%" />
  <br />
  <sub>Contribution history, rendered automatically.</sub>
</div>

---

<a id="contact"></a>

## ◈ Contact

<div align="center">
  <p>Open to meaningful collaborations, hackathons, and opportunities to build useful products.</p>
  <p>
    <a href="mailto:Barathvenkatesh@users.noreply.github.com"><img src="https://img.shields.io/badge/Email-141a22?style=for-the-badge&logo=gmail&logoColor=d7b46a" alt="Email" /></a>
    &nbsp;
    <a href="https://github.com/Barathvenkatesh"><img src="https://img.shields.io/badge/GitHub-141a22?style=for-the-badge&logo=github&logoColor=d7b46a" alt="GitHub" /></a>
  </p>
</div>

<br />

<div align="center">
  <img src="assets/footer.svg" alt="Built with intent" width="100%" />
</div>
