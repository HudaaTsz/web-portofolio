<template>
  <section id="karya" class="section">
    <div class="wrap">
      <div class="section-header">
        <p class="eyebrow">PORTFOLIO</p>
        <h2>Karya Pilihan</h2>
        <p class="section-description">
          Beberapa proyek yang saya bangun untuk mengembangkan kemampuan
          di bidang Web Development, DevOps, dan Cloud Computing.
        </p>
      </div>

      <div class="project-grid">
        <article class="project-card">
          <span class="tag">Vue.js</span>
          <h3>Website Portfolio</h3>
          <p>
            Website portfolio pribadi yang dibangun menggunakan Vue 3,
            Vite, dan CSS modern dengan desain minimalis.
          </p>
        </article>

        <article class="project-card">
          <span class="tag">Laravel</span>
          <h3>E-Commerce</h3>
          <p>
            Aplikasi e-commerce menggunakan Laravel 12, Vue.js,
            Docker, dan MariaDB dengan implementasi CI/CD.
          </p>
        </article>

        <article class="project-card">
          <span class="tag">DevOps</span>
          <h3>Server Deployment</h3>
          <p>
            Deployment aplikasi menggunakan Docker, GitHub Actions,
            Nginx, dan VPS Ubuntu.
          </p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.section {
  padding: 100px 0;
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.eyebrow {
  color: var(--accent);
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.section-header h2 {
  margin: 12px 0;
  font-size: 42px;
}

.section-description {
  max-width: 650px;
  margin: auto;
  color: var(--ink-soft);
  line-height: 1.8;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 24px;
}

.project-card {
  padding: 28px;
  border: 1px solid var(--border);
  border-radius: 20px;
  background: #fff;
  transition: .25s ease;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 30px rgba(0,0,0,.08);
}

.tag {
  display: inline-block;
  padding: 6px 12px;
  border-radius: 999px;
  background: rgba(0,0,0,.05);
  font-size: 12px;
  margin-bottom: 16px;
}

.project-card h3 {
  margin-bottom: 12px;
}

.project-card p {
  color: var(--ink-soft);
  line-height: 1.7;
}
</style>