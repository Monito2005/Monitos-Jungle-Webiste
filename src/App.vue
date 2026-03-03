<script setup>
const profile = {
  name: 'Monito',
  role: 'Creative dev, pixel dreamer, internet archaeologist',
  bio: 'Building weird little web experiments, writing dev logs, and sharing ideas from the glow of a CRT monitor.',
  nowPlaying: 'Jet Set Radio Future OST',
  location: 'Online / Earth-616',
}

const featuredProjects = [
  {
    name: 'Monito Visual Lab',
    status: 'In Progress',
    description: 'A playground for interactive shaders, particle toys, and web audio experiments.',
    link: '#',
  },
  {
    name: 'Pixel Journal',
    status: 'Live',
    description: 'A tiny app where I publish one pixel scene + one short story every week.',
    link: '#',
  },
  {
    name: 'Retro UI Pack',
    status: 'Draft',
    description: 'Reusable CSS components inspired by old arcade dashboards and forum skins.',
    link: '#',
  },
]

const posts = [
  {
    title: 'Launch Day: Welcome to the Monito Zone',
    date: 'Mar 3, 2026',
    category: 'Site Update',
    excerpt:
      'Finally shipping my personal corner of the web. This site will hold experiments, essays, sketches, and occasional chaos.',
    readTime: '3 min',
  },
  {
    title: 'How I Build “Play First” Interfaces',
    date: 'Feb 25, 2026',
    category: 'Design',
    excerpt:
      'My process for making UI that feels tactile and fun before it feels “corporate.” Includes color systems, sound cues, and micro-motion.',
    readTime: '7 min',
  },
  {
    title: 'Dev Log #12: Turning Glitches Into Features',
    date: 'Feb 18, 2026',
    category: 'Dev Log',
    excerpt:
      'A rendering bug created a rad distortion effect, so I embraced it and made it part of the final interaction.',
    readTime: '5 min',
  },
]
</script>

<template>
  <div class="page-wrap">
    <div class="noise-layer" aria-hidden="true"></div>

    <header class="hero panel">
      <p class="hero-kicker">WELCOME TO MY PAGE</p>
      <h1>{{ profile.name }}</h1>
      <p class="hero-role">{{ profile.role }}</p>
      <p class="hero-bio">{{ profile.bio }}</p>

      <div class="hero-meta">
        <span>📍 {{ profile.location }}</span>
        <span>🎧 Now Playing: {{ profile.nowPlaying }}</span>
      </div>
    </header>

    <main class="content-grid">
      <section class="panel blog-panel">
        <div class="section-title-row">
          <h2>Latest Posts</h2>
          <span class="pill">Blog Feed</span>
        </div>

        <article v-for="post in posts" :key="post.title" class="post-card">
          <div class="post-topline">
            <span class="tag">{{ post.category }}</span>
            <span class="date">{{ post.date }}</span>
          </div>

          <h3>{{ post.title }}</h3>
          <p>{{ post.excerpt }}</p>

          <div class="post-footer">
            <span>{{ post.readTime }} read</span>
            <a href="#" aria-label="Read blog post">Read entry →</a>
          </div>
        </article>
      </section>

      <aside class="sidebar">
        <section class="panel sidebar-section">
          <div class="section-title-row">
            <h2>Featured Projects</h2>
            <span class="pill alt">WIP</span>
          </div>

          <ul class="project-list">
            <li v-for="project in featuredProjects" :key="project.name" class="project-card">
              <div class="project-head">
                <h3>{{ project.name }}</h3>
                <span class="status">{{ project.status }}</span>
              </div>
              <p>{{ project.description }}</p>
              <a :href="project.link">Open project ↗</a>
            </li>
          </ul>
        </section>

        <section class="panel sidebar-section updates-panel">
          <h2>How to Update This Site</h2>
          <ol>
            <li>Edit `posts` in this file to publish new blog entries.</li>
            <li>Edit `featuredProjects` to show what you are building.</li>
            <li>Update profile text at the top for your latest vibe.</li>
          </ol>
        </section>
      </aside>
    </main>
  </div>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  font-family: 'Trebuchet MS', 'Verdana', sans-serif;
  color: #f5f5f5;
  background:
    radial-gradient(circle at 20% 10%, #35313f 0%, #141320 40%),
    linear-gradient(180deg, #111018, #07080f);
}

.page-wrap {
  position: relative;
  min-height: 100vh;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.noise-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  opacity: 0.09;
  background-image: radial-gradient(#ffffff 0.55px, transparent 0.55px);
  background-size: 4px 4px;
}

.panel {
  border: 2px solid #ffd45e;
  border-radius: 12px;
  background: linear-gradient(180deg, #1f2230 0%, #141825 100%);
  box-shadow:
    0 0 0 2px #141414,
    0 16px 35px rgb(0 0 0 / 0.45);
}

.hero {
  position: relative;
  padding: 2rem;
  margin-bottom: 1.5rem;
  overflow: hidden;
}

.hero::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(125deg, rgb(255 127 95 / 0.12), rgb(90 67 255 / 0.1));
  pointer-events: none;
}

.hero-kicker {
  margin: 0;
  letter-spacing: 0.14rem;
  font-size: 0.78rem;
  color: #ffd45e;
  font-weight: 700;
}

h1 {
  margin: 0.5rem 0 0;
  font-size: clamp(2rem, 4vw, 3.4rem);
  line-height: 1.05;
  text-shadow: 0 0 20px rgb(255 183 0 / 0.2);
}

.hero-role {
  margin: 0.8rem 0 0;
  color: #8fd4ff;
  font-size: 1rem;
}

.hero-bio {
  margin: 0.8rem 0 0;
  max-width: 70ch;
  color: #e5e8ef;
}

.hero-meta {
  margin-top: 1.1rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
}

.hero-meta span {
  background: #0f1220;
  border: 1px solid #334363;
  border-radius: 999px;
  padding: 0.35rem 0.7rem;
  font-size: 0.85rem;
}

.content-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 1.2rem;
}

.blog-panel,
.sidebar-section {
  padding: 1.1rem;
}

.section-title-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.8rem;
}

h2 {
  margin: 0;
  font-size: 1.2rem;
}

.pill {
  border: 1px solid #ffd45e;
  color: #ffd45e;
  border-radius: 999px;
  padding: 0.2rem 0.6rem;
  font-size: 0.75rem;
  font-weight: 700;
}

.pill.alt {
  color: #8fd4ff;
  border-color: #8fd4ff;
}

.post-card {
  border: 1px solid #3a4460;
  background: #101523;
  border-radius: 10px;
  padding: 0.95rem;
  margin-top: 0.9rem;
}

.post-topline {
  display: flex;
  justify-content: space-between;
  gap: 0.8rem;
  font-size: 0.8rem;
}

.tag {
  color: #ffe083;
  font-weight: 700;
}

.date {
  color: #adbad6;
}

.post-card h3 {
  margin: 0.4rem 0;
  font-size: 1.08rem;
}

.post-card p {
  margin: 0;
  color: #cfd7ea;
  font-size: 0.95rem;
  line-height: 1.45;
}

.post-footer {
  margin-top: 0.7rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.85rem;
}

a {
  color: #7ec8ff;
  text-decoration: none;
  font-weight: 700;
}

a:hover {
  color: #b8e3ff;
}

.sidebar {
  display: grid;
  align-content: start;
  gap: 1rem;
}

.project-list {
  margin: 0.8rem 0 0;
  padding: 0;
  list-style: none;
  display: grid;
  gap: 0.7rem;
}

.project-card {
  background: #101523;
  border: 1px solid #374567;
  border-radius: 8px;
  padding: 0.8rem;
}

.project-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.6rem;
}

.project-head h3 {
  margin: 0;
  font-size: 1rem;
}

.status {
  background: #19381d;
  border: 1px solid #57c866;
  color: #90f89f;
  border-radius: 999px;
  padding: 0.15rem 0.45rem;
  font-size: 0.73rem;
}

.project-card p {
  margin: 0.5rem 0;
  color: #ced8ee;
  font-size: 0.9rem;
}

.updates-panel ol {
  margin: 0.8rem 0 0;
  padding-left: 1.1rem;
  color: #d8e0f1;
  line-height: 1.5;
}

@media (max-width: 900px) {
  .content-grid {
    grid-template-columns: 1fr;
  }

  .page-wrap {
    padding: 1rem;
  }
}
</style>
