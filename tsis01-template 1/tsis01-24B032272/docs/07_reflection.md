# Reflection (400-600 words)

## From first prompt to launch
I started by giving the AI assistant (Claude) the course template and the assignment screenshot, and asked it to split the work between us because I had only about two hours. The assistant proposed a small scope: one static page with About, Skills, Projects and Contact sections, three languages (kk, ru, en), no backend and free hosting on GitHub Pages. It generated the site file and the first versions of the requirements, privacy, design and testing documents. After that I replaced the placeholder text with my real information: my school, interests, achievements, my science project topics and my email. I then uploaded everything to a public GitHub repository, turned on GitHub Pages and filled in `submission.json` and the submission files. I did not use a separate vibe-coding platform; the AI work happened in the Claude chat and the hosting is GitHub Pages.

## What I verified
- I opened the hosted site and tested the language buttons (KK, RU, EN) and every navigation link myself.
- I checked the layout on a phone and in a narrow desktop window, in light and dark mode.
- I ran the ten test cases in `tests.csv` and recorded the results.
- I confirmed that the public URL uses https and that the repository contains no passwords or tokens.
- I rewrote my "About" and "Projects" text so that it contains only true statements, for example that the project is based on scientific papers written by others.
- I asked the AI to review the code. It found a low-contrast active button in dark mode and a missing favicon, and I fixed both.
- I found one AI mistake: the assistant first said GitHub Pages can publish the `/src` folder. This was wrong, because Pages only accepts the root or `/docs`. I fixed it with a redirecting `index.html` in the repository root.

## Remaining limitations
- The Russian and Kazakh texts were translated by AI and were not reviewed by a native speaker, so some wording may sound unnatural.
- The site is a single static page with embedded CSS and JavaScript, so it is simple but not very modular.
- Project descriptions are short and have no screenshots or links to the original papers.
- There is no CV download and no contact form; visitors must use the email link, and the public address may receive spam.

## Next improvement
First, I would ask a native Kazakh speaker and a native Russian speaker to review the translations. Second, I would add more detail to each project, with images that I own or that have a clear licence, and links to the sources I used. Third, I would split the code into separate HTML, CSS and JavaScript files and add automated checks (an HTML validator and Lighthouse) that run on every commit. Finally, I would learn more about how the code works, because in this project the AI wrote most of the first version and my main contribution was choosing the content, testing, and correcting mistakes. Next time I want to be able to explain and change every part of the code myself.
