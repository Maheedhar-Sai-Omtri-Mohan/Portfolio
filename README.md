🚀 Maheedhar Sai Omtri Mohan — Personal Portfolio

Software Engineer · DevOps · AI/ML · Published Researcher
Live portfolio website built with vanilla HTML, CSS, and JavaScript — no frameworks, no dependencies.


🌐 Live Demo
maheedhar.dev  ·  LinkedIn  ·  arXiv Paper 1  ·  arXiv Paper 2

📸 Preview
<p align="center">
  <img src="profile.jpg" alt="Maheedhar Sai" width="180" style="border-radius:50%"/>
</p>

✨ Features

⚡ Animated particle canvas background — floating nodes with connecting lines
🖱️ Custom cursor — dual-ring cursor with hover morphing
🌀 Spinning photo rings — conic gradient orbital rings around profile photo
📜 Scroll reveal animations — sections fade + slide in on viewport entry
🃏 Project highlight cards — animated bullet points stagger in per card with metric pop animations
📊 Animated metric bars — progress bars animate on scroll into view
🎨 Color-coded tech badges — AI/ML · DevOps · Cloud · Python each in distinct colors with shimmer on hover
📱 Fully responsive — mobile, tablet, and desktop
🌙 Dark theme — deep space background with mint-green + indigo accent palette


🗂️ File Structure
portfolio/
├── index.html       ← All content & structure
├── style.css        ← All styles & animations
├── profile.jpg      ← Profile photo (replace to update)
├── resume.pdf       ← Resume download (replace to update)
└── README.md        ← This file

🛠️ How to Use
1. Clone the repo
bashgit clone https://github.com/yourusername/portfolio.git
cd portfolio
2. Open locally
bash# Just open in browser — no build step needed
open index.html
Or use Live Server in VS Code for hot reload.
3. Deploy
Works on any static hosting platform:
PlatformCommand / StepsGitHub PagesPush to main → Settings → Pages → Deploy from branchNetlifyDrag & drop the folder at app.netlify.comVercelnpx vercel in the project folder

✏️ Customization
Update your photo
Replace profile.jpg with your own photo (keep the same filename).
Recommended size: 600×750px, portrait orientation.
Update your resume
Replace resume.pdf with your latest resume (keep the same filename).
Change accent colors
Open style.css and edit the CSS variables at the top:
css:root {
  --accent: #00ffb3;   /* main accent — mint green  */
  --a2:     #6366f1;   /* secondary — indigo        */
  --g1: linear-gradient(135deg, #00ffb3, #6366f1);  /* primary gradient */
}
Update content
All content is in index.html. Each section is clearly commented:
html<!-- ══════ HERO       ══════ -->
<!-- ══════ ABOUT      ══════ -->
<!-- ══════ SKILLS     ══════ -->
<!-- ══════ EXPERIENCE ══════ -->
<!-- ══════ PROJECTS   ══════ -->
<!-- ══════ PUBLICATIONS ════ -->
<!-- ══════ EDUCATION  ══════ -->
<!-- ══════ RESUME     ══════ -->
<!-- ══════ CONTACT    ══════ -->

🧰 Tech Stack
LayerTechnologyStructureHTML5StylingCSS3 (custom properties, grid, flexbox, keyframes)AnimationsVanilla JavaScript (IntersectionObserver, Canvas API, requestAnimationFrame)FontsGoogle Fonts — Syne · DM Sans · JetBrains MonoHostingGitHub Pages / Netlify / Vercel
Zero dependencies. Zero frameworks. Zero build step.

📄 Sections
SectionDescriptionHeroName, role, tech pills, key stats, CTA buttons, animated profile photoAboutBio, highlight cards, quantified impact bars, "What I bring" listSkills6 categorized skill cards — DevOps, AI/ML, Backend, Languages, Observability, DatabasesExperienceTimeline with 3 roles — full bullet points, tech tags, datesProjects6 project cards with animated highlights, metric strips, architecture pillsPublications2 arXiv research papers with bullet summariesEducationDegree cards + trainings + leadershipResumePreview card + download buttonContactLinks to email, phone, LinkedIn, arXiv papers

📬 Contact
📧 Emailmomtrimo@gmu.edu📧 Alt Emailmaheedhar.msinusa@gmail.com
📱 Phone+1 (571) 663-8140
💼 LinkedInlinkedin.com/in/omtri-m-maheedhar-sai
📑 ResearchTRUST Agents — arXiv:2604.12184
📑 ResearchMultilingual LM — arXiv:2502.04269

📜 License
This portfolio is open source — feel free to fork and adapt it for your own use.
If you do, a ⭐ star on the repo is appreciated!
