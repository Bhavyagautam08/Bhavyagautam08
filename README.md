<div align="center">

# Bhavya Gautam

**Full-Stack & AI Developer**
Backend engineering · Distributed systems · LLM applications

B.Tech Computer Science (Data Science and Analytics) · IIIT Nagpur · Class of 2028

<a href="https://github.com/Bhavyagautam08"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-1f2937?style=for-the-badge&logo=github&logoColor=67e8f9"></a> <a href="https://www.linkedin.com/in/bhavyagautam06"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-1f2937?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBmaWxsPSIjNjdlOGY5IiBkPSJNMjAuNDQ3IDIwLjQ1MmgtMy41NTR2LTUuNTY5YzAtMS4zMjgtLjAyNy0zLjAzNy0xLjg1Mi0zLjAzNy0xLjg1MyAwLTIuMTM2IDEuNDQ1LTIuMTM2IDIuOTM5djUuNjY3SDkuMzUxVjloMy40MTR2MS41NjFoLjA0NmMuNDc3LS45IDEuNjM3LTEuODUgMy4zNy0xLjg1IDMuNjAxIDAgNC4yNjcgMi4zNyA0LjI2NyA1LjQ1NXY2LjI4NnpNNS4zMzcgNy40MzNjLTEuMTQ0IDAtMi4wNjMtLjkyNi0yLjA2My0yLjA2NSAwLTEuMTM4LjkyLTIuMDYzIDIuMDYzLTIuMDYzIDEuMTQgMCAyLjA2NC45MjUgMi4wNjQgMi4wNjMgMCAxLjEzOS0uOTI1IDIuMDY1LTIuMDY0IDIuMDY1em0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHYxMS40NTJ6TTIyLjIyNSAwSDEuNzcxQy43OTIgMCAwIC43NzQgMCAxLjcyOXYyMC41NDJDMCAyMy4yMjcuNzkyIDI0IDEuNzcxIDI0aDIwLjQ1MUMyMy4yIDI0IDI0IDIzLjIyNyAyNCAyMi4yNzFWMS43MjlDMjQgLjc3NCAyMy4yIDAgMjIuMjIyIDBoLjAwM3oiLz48L3N2Zz4%3D"></a> <a href="https://leetcode.com/u/_bhavya_0608/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-1f2937?style=for-the-badge&logo=leetcode&logoColor=67e8f9"></a> <a href="https://www.codechef.com/users/bgautam_0608"><img alt="CodeChef" src="https://img.shields.io/badge/CodeChef-1f2937?style=for-the-badge&logo=codechef&logoColor=67e8f9"></a>

</div>

## About

I'm a Computer Science undergraduate at IIIT Nagpur building full-stack and AI-powered software, with a focus on backend engineering. I'm most interested in the parts of a system that have to stay correct under concurrency and failure: transactional guarantees, queues, idempotency, worker coordination and caching. On the AI side I build LLM and retrieval-augmented generation (RAG) applications in Python. I solve problems competitively in C++, and I like turning a hard engineering problem into software that is practical to use.

## Achievements

<div align="center">

<p>
  <img alt="Flipkart GRiD 8.0: National Semi-Finalist" src="https://img.shields.io/badge/Flipkart%20GRiD%208.0-National%20Semi--Finalist-0e7490?style=for-the-badge&logo=flipkart&logoColor=67e8f9&labelColor=1f2937">
</p>
<p>
  <a href="https://leetcode.com/u/_bhavya_0608/"><img alt="LeetCode: 1750+ Rating" src="https://img.shields.io/badge/LeetCode-1750%2B%20Rating-0e7490?style=for-the-badge&logo=leetcode&logoColor=67e8f9&labelColor=1f2937"></a>
  <a href="https://leetcode.com/u/_bhavya_0608/"><img alt="LeetCode: 450+ Solved" src="https://img.shields.io/badge/LeetCode-450%2B%20Solved-0e7490?style=for-the-badge&logo=leetcode&logoColor=67e8f9&labelColor=1f2937"></a>
  <a href="https://www.codechef.com/users/bgautam_0608"><img alt="CodeChef: 3 Star" src="https://img.shields.io/badge/CodeChef-3%20Star-0e7490?style=for-the-badge&logo=codechef&logoColor=67e8f9&labelColor=1f2937"></a>
</p>

</div>

## Featured Projects

<table>
  <tr>
    <td>
      <h3><a href="https://github.com/Bhavyagautam08/distributed-job-system">JobMesh</a></h3>
      <p>Distributed job-processing platform: Node.js API, PostgreSQL as the durable source of truth, Redis Streams for delivery, competing workers and a React operations dashboard.</p>
      <ul>
      <li><b>Transactional outbox:</b> a job and its <code>JOB_CREATED</code> event commit in one PostgreSQL transaction, then an outbox publisher forwards events to Redis Streams.</li>
      <li><b>Safe concurrent claims:</b> workers claim due jobs with conditional PostgreSQL updates, so only one worker executes a given job.</li>
      <li><b>Idempotent submissions</b> scoped to the authenticated user, with recorded attempts, delayed retries and a configurable attempt limit.</li>
      <li><b>Stuck-job recovery:</b> reconciliation requeues or fails stale running jobs based on remaining attempts.</li>
      <li>Session-based auth with expiring, revocable sessions; CI builds the frontend and runs backend tests against PostgreSQL.</li>
      </ul>
      <p><code>Node.js</code> &nbsp;·&nbsp; <code>Express</code> &nbsp;·&nbsp; <code>TypeScript</code> &nbsp;·&nbsp; <code>React</code> &nbsp;·&nbsp; <code>PostgreSQL</code> &nbsp;·&nbsp; <code>Redis Streams</code> &nbsp;·&nbsp; <code>Docker</code> &nbsp;·&nbsp; <code>GitHub Actions</code></p>
      <p><a href="https://github.com/Bhavyagautam08/distributed-job-system"><b>View repository</b></a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <h3><a href="https://github.com/Bhavyagautam08/ANPR">Indian ANPR</a></h3>
      <p>Two-stage license plate detection and recognition pipeline for Indian vehicles: a fine-tuned YOLO11n detector followed by PaddleOCR with preprocessing and plate-format heuristics.</p>
      <ul>
      <li><b>Detector:</b> 99.5% mAP@0.50 on the validation split (50 epochs, 640 px), about 4.2 ms per frame on an RTX 2050.</li>
      <li><b>Measured OCR iterations:</b> exact-match accuracy raised from 44.2% to 56.2% and character error rate cut from 24.2% to 12.1% on a 602-image evaluation, using tighter crops, 2x bicubic upsampling and positional text normalization.</li>
      <li><b>Documented dead ends:</b> CLAHE preprocessing and a custom CRNN-BiLSTM recognizer were tested and dropped, with the reasons recorded.</li>
      <li>Dataset tooling converts Pascal VOC annotations to YOLO labels with a seeded 70/15/15 split.</li>
      </ul>
      <p><code>Python</code> &nbsp;·&nbsp; <code>YOLO11</code> &nbsp;·&nbsp; <code>PaddleOCR</code> &nbsp;·&nbsp; <code>OpenCV</code> &nbsp;·&nbsp; <code>PyTorch</code></p>
      <p><a href="https://github.com/Bhavyagautam08/ANPR"><b>View repository</b></a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <h3><a href="https://github.com/Bhavyagautam08/Maren">Maren</a></h3>
      <p>Full-stack e-commerce platform on Next.js 16 and Express 5 with OTP-verified sign-up, JWT access and refresh tokens, Redis-backed OTP and caching, and an admin panel.</p>
      <ul>
      <li><b>Auth:</b> email OTP verification on sign-up (Nodemailer) and JWT access and refresh token flow.</li>
      <li><b>Commerce flow:</b> product listing and filtering, cart, order placement and history, plus an admin panel for products and orders.</li>
      <li><b>Scale testing:</b> repeatable seed script for 1,000+ products, configurable up to 100,000 for benchmarking.</li>
      <li>Request validation with Zod; Redis caching can be toggled off for local development; deployment guides for Vercel and Render.</li>
      </ul>
      <p><code>Next.js</code> &nbsp;·&nbsp; <code>React</code> &nbsp;·&nbsp; <code>Node.js</code> &nbsp;·&nbsp; <code>Express</code> &nbsp;·&nbsp; <code>MongoDB</code> &nbsp;·&nbsp; <code>Redis</code> &nbsp;·&nbsp; <code>Zod</code></p>
      <p><a href="https://github.com/Bhavyagautam08/Maren"><b>View repository</b></a></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <h3><a href="https://github.com/Bhavyagautam08/Financial_Analytics_Engine">Financial Analytics Engine</a></h3>
      <p>Expense tracking application with linear-regression budget forecasting, scheduled recurring transactions and an analytics dashboard.</p>
      <ul>
      <li><b>Forecasting:</b> linear-regression prediction of month-end spending against monthly budgets.</li>
      <li><b>Recurring transactions:</b> daily, weekly, monthly and yearly schedules executed by <code>node-cron</code> jobs.</li>
      <li><b>API hardening:</b> JWT auth, bcrypt password hashing, tiered rate limiting and interactive Swagger documentation.</li>
      <li>React and Chart.js dashboard for category-wise and monthly analytics.</li>
      </ul>
      <p><code>Node.js</code> &nbsp;·&nbsp; <code>Express</code> &nbsp;·&nbsp; <code>MongoDB</code> &nbsp;·&nbsp; <code>React</code> &nbsp;·&nbsp; <code>Chart.js</code> &nbsp;·&nbsp; <code>Tailwind CSS</code></p>
      <p><a href="https://github.com/Bhavyagautam08/Financial_Analytics_Engine"><b>View repository</b></a></p>
    </td>
  </tr>
</table>

## Technical Stack

<table>
  <tr>
    <td width="160"><b>Languages</b></td>
    <td>
      <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-1f2937?style=flat-square&logo=cplusplus&logoColor=67e8f9">
      <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-1f2937?style=flat-square&logo=javascript&logoColor=67e8f9">
      <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1f2937?style=flat-square&logo=typescript&logoColor=67e8f9">
      <img alt="Python" src="https://img.shields.io/badge/Python-1f2937?style=flat-square&logo=python&logoColor=67e8f9">
    </td>
  </tr>
  <tr>
    <td width="160"><b>Frontend</b></td>
    <td>
      <img alt="React.js" src="https://img.shields.io/badge/React.js-1f2937?style=flat-square&logo=react&logoColor=67e8f9">
      <img alt="Next.js" src="https://img.shields.io/badge/Next.js-1f2937?style=flat-square&logo=nextdotjs&logoColor=67e8f9">
      <img alt="HTML5" src="https://img.shields.io/badge/HTML5-1f2937?style=flat-square&logo=html5&logoColor=67e8f9">
      <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1f2937?style=flat-square&logo=css3&logoColor=67e8f9">
      <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-1f2937?style=flat-square&logo=tailwindcss&logoColor=67e8f9">
    </td>
  </tr>
  <tr>
    <td width="160"><b>Backend</b></td>
    <td>
      <img alt="Node.js" src="https://img.shields.io/badge/Node.js-1f2937?style=flat-square&logo=nodedotjs&logoColor=67e8f9">
      <img alt="Express.js" src="https://img.shields.io/badge/Express.js-1f2937?style=flat-square&logo=express&logoColor=67e8f9">
      <img alt="REST APIs" src="https://img.shields.io/badge/REST%20APIs-1f2937?style=flat-square">
    </td>
  </tr>
  <tr>
    <td width="160"><b>Data and Caching</b></td>
    <td>
      <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-1f2937?style=flat-square&logo=postgresql&logoColor=67e8f9">
      <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-1f2937?style=flat-square&logo=mongodb&logoColor=67e8f9">
      <img alt="Redis" src="https://img.shields.io/badge/Redis-1f2937?style=flat-square&logo=redis&logoColor=67e8f9">
    </td>
  </tr>
  <tr>
    <td width="160"><b>DevOps and Tools</b></td>
    <td>
      <img alt="Docker" src="https://img.shields.io/badge/Docker-1f2937?style=flat-square&logo=docker&logoColor=67e8f9">
      <img alt="Git" src="https://img.shields.io/badge/Git-1f2937?style=flat-square&logo=git&logoColor=67e8f9">
      <img alt="GitHub" src="https://img.shields.io/badge/GitHub-1f2937?style=flat-square&logo=github&logoColor=67e8f9">
      <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-1f2937?style=flat-square&logo=githubactions&logoColor=67e8f9">
      <img alt="Postman" src="https://img.shields.io/badge/Postman-1f2937?style=flat-square&logo=postman&logoColor=67e8f9">
      <img alt="npm" src="https://img.shields.io/badge/npm-1f2937?style=flat-square&logo=npm&logoColor=67e8f9">
    </td>
  </tr>
  <tr>
    <td width="160"><b>AI Engineering</b></td>
    <td>
      <img alt="LLMs" src="https://img.shields.io/badge/LLMs-1f2937?style=flat-square">
      <img alt="RAG" src="https://img.shields.io/badge/RAG-1f2937?style=flat-square">
      <img alt="Generative AI" src="https://img.shields.io/badge/Generative%20AI-1f2937?style=flat-square">
      <img alt="Python AI Applications" src="https://img.shields.io/badge/Python%20AI%20Applications-1f2937?style=flat-square&logo=python&logoColor=67e8f9">
      <img alt="Computer Vision" src="https://img.shields.io/badge/Computer%20Vision-1f2937?style=flat-square">
      <img alt="YOLO" src="https://img.shields.io/badge/YOLO-1f2937?style=flat-square">
      <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-1f2937?style=flat-square&logo=opencv&logoColor=67e8f9">
    </td>
  </tr>
</table>

## GitHub Activity

<div align="center">

<a href="https://github.com/Bhavyagautam08"><img alt="GitHub stats for Bhavyagautam08: commits, pull requests, issues and stars" src="https://github-readme-stats.vercel.app/api?username=Bhavyagautam08&show_icons=true&hide_rank=true&hide_border=false&border_radius=8&bg_color=0d1117&title_color=67e8f9&text_color=c9d1d9&icon_color=22d3ee&border_color=21262d" height="165"></a>
<a href="https://github.com/Bhavyagautam08?tab=repositories"><img alt="Most used programming languages across Bhavyagautam08's repositories" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Bhavyagautam08&layout=compact&langs_count=6&hide_border=false&border_radius=8&bg_color=0d1117&title_color=67e8f9&text_color=c9d1d9&border_color=21262d" height="165"></a>

<a href="https://github.com/Bhavyagautam08"><img alt="Contribution streak and total contributions for Bhavyagautam08" src="https://streak-stats.demolab.com/?user=Bhavyagautam08&background=0D1117&border=21262D&stroke=21262D&ring=22D3EE&fire=22D3EE&currStreakNum=C9D1D9&currStreakLabel=67E8F9&sideNums=C9D1D9&sideLabels=8B949E&dates=8B949E&hide_border=false&border_radius=8"></a>

</div>
