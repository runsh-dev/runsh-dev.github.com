<script setup lang="ts">
import { useData, withBase } from "vitepress";
const { theme, frontmatter } = useData();
</script>

<template>
  <footer
    v-if="theme.footer && frontmatter.footer !== false"
    class="journal-footer"
  >
    <div class="footer-inner site-width">
      <div class="footer-brand">
        <a :href="withBase('/')"
          >Life & BLOG<span aria-hidden="true">.</span></a
        >
        <p>生活在继续，记录也在继续。</p>
      </div>
      <div class="footer-details">
        <nav aria-label="页脚导航">
          <a :href="withBase('/articles')">文章归档</a
          ><a :href="withBase('/about')">关于我</a
          ><a
            href="https://github.com/runsh-dev"
            target="_blank"
            rel="noreferrer"
            >GitHub ↗</a
          >
        </nav>
        <p v-if="theme.footer?.message" v-html="theme.footer.message" />
        <p v-if="theme.footer?.copyright" v-html="theme.footer.copyright" />
      </div>
    </div>
  </footer>
</template>

<style scoped>
.journal-footer {
  border-top: 1px solid var(--yohaku-border);
}
.footer-inner {
  display: flex;
  align-items: start;
  justify-content: space-between;
  gap: 2rem;
  padding: 2.5rem 0;
}
.footer-brand > a {
  font-size: 1rem;
  font-weight: 650;
  letter-spacing: -0.035em;
  color: var(--yohaku-neutral-10);
}
.footer-brand > a span {
  color: var(--yohaku-link-color);
}
.footer-brand p {
  margin-top: 0.5rem;
  color: var(--yohaku-neutral-6);
  font-size: 0.75rem;
}
.footer-details {
  text-align: right;
}
nav {
  display: flex;
  justify-content: end;
  gap: 1.25rem;
  margin-bottom: 0.75rem;
  font-size: 0.6875rem;
  color: var(--yohaku-neutral-7);
}
nav a {
  display: inline-flex;
  align-items: center;
  min-height: 2.75rem;
}
nav a:hover {
  color: var(--yohaku-link-hover);
}
.footer-details > p {
  color: var(--yohaku-neutral-6);
  font-size: 0.625rem;
  line-height: 1.8;
}
@media (max-width: 640px) {
  .footer-inner {
    flex-direction: column;
    gap: 1rem;
    padding: 2rem 0;
  }
  .footer-details {
    text-align: left;
  }
  nav {
    justify-content: start;
    margin-bottom: 0.5rem;
  }
}
</style>
