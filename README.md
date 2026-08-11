<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  <style>
    :root {
      --bg: #0f172a;
      --card-bg: #1e293b;
      --accent: #38bdf8;
      --text: #f8fafc;
      --text-muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      padding: 3rem 1rem;
    }

    header h1 {
      font-size: 2.5rem;
      color: var(--accent);
      margin-bottom: 0.5rem;
    }

    header p {
      font-size: 1.2rem;
      color: var(--text-muted);
    }

    section {
      margin-bottom: 3rem;
    }

    h2 {
      font-size: 1.8rem;
      border-bottom: 2px solid var(--accent);
      display: inline-block;
      margin-bottom: 1.5rem;
      padding-bottom: 0.3rem;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 1rem;
    }

    .skill-card {
      background: var(--card-bg);
      padding: 1rem;
      border-radius: 8px;
      text-align: center;
      font-weight: bold;
      border: 1px solid #334155;
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.5rem;
    }

    .project-card {
      background: var(--card-bg);
      border-radius: 10px;
      padding: 1.5rem;
      border: 1px solid #334155;
      transition: transform 0.2s ease;
    }

    .project-card:hover {
      transform: translateY(-5px);
    }

    .project-card h3 {
      margin-bottom: 0.5rem;
      color: var(--accent);
    }

    .project-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 1rem;
    }

    .project-card a {
      color: var(--accent);
      text-decoration: none;
      font-weight: bold;
    }

    .contact {
      background: var(--card-bg);
      padding: 2rem;
      border-radius: 10px;
      text-align: center;
    }

    .contact a {
      display: inline-block;
      margin: 0.5rem 1rem;
      color: var(--accent);
      text-decoration: none;
      font-weight: bold;
    }

    footer {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>

  <div class="container">
    <header>
      <h1>Your Name</h1>
      <p>Web Developer & Technology Enthusiast</p>
    </header>

    <section id="about">
      <h2>About Me</h2>
      <p>
        Welcome to my portfolio! I am a passionate developer focused on building modern, functional, and user-friendly web applications. I love solving problems through clean code and efficient design.
      </p>
    </section>

    <section id="skills">
      <h2>Skills</h2>
      <div class="skills-grid">
        <div class="skill-card">HTML / CSS</div>
        <div class="skill-card">JavaScript</div>
        <div class="skill-card">C Programming</div>
        <div class="skill-card">PHP</div>
        <div class="skill-card">Git / GitHub</div>
      </div>
    </section>

    <section id="projects">
      <h2>Projects</h2>
      <div class="projects-grid">
        <div class="project-card">
          <h3>Project Title 1</h3>
          <p>A brief description of the web application or project you created and the tools used.</p>
          <a href="#" target="_blank">View Project &rarr;</a>
        </div>
        <div class="project-card">
          <h3>Project Title 2</h3>
          <p>Another project showcasing your technical capabilities or design skills.</p>
          <a href="#" target="_blank">View Project &rarr;</a>
        </div>
      </div>
    </section>

    <section id="contact">
      <h2>Get In Touch</h2>
      <div class="contact">
        <p>Feel free to reach out for collaborations or project inquiries!</p>
        <br>
        <a href="mailto:your.email@example.com">Email Me</a>
        <a href="https://github.com" target="_blank">GitHub</a>
        <a href="https://linkedin.com" target="_blank">LinkedIn</a>
      </div>
    </section>

    <footer>
      <p>&copy; 2026 Your Name. All rights reserved.</p>
    </footer>
  </div>

</body>
</html>
