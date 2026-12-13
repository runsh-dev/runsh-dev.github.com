<script setup lang="ts">
import { computed } from "vue";
import { useData, withBase } from "vitepress";

const props = withDefaults(
  defineProps<{
    isPost?: boolean;
  }>(),
  {
    isPost: false,
  },
);

const { frontmatter, page } = useData();

const title = computed(() => frontmatter.value.title);
const subtitle = computed(() => frontmatter.value.subtitle);
const date = computed(() => {
  const value = frontmatter.value.date;
  if (!value) return "";
  if (typeof value === "string") return value.slice(0, 10);
  if (value instanceof Date) return value.toISOString().slice(0, 10);
  return value.defaultDate || value.raw || "";
});
const displayDate = computed(() =>
  date.value.replace(/^(\d{4})-0?(\d{1,2})-0?(\d{1,2})$/, "$1 年 $2 月 $3 日"),
);
const tags = computed<string[]>(() => frontmatter.value.tags || []);
const category = computed(() => {
  const categories = frontmatter.value.categories;
  if (Array.isArray(categories) && categories.length) return categories[0];
  if (typeof categories === "string" && categories) return categories;
  return tags.value[0] || "随笔";
});
const categoryLink = computed(() => {
  if (category.value === "账单信息") return "/posts/bills/";
  const match = page.value.relativePath.match(/^posts\/([^/]+)\//);
  if (match && !/^\d{4}$/.test(match[1])) return `/posts/${match[1]}/`;
  return "";
});
const author = computed(() => frontmatter.value.author || "RUNSH");
const readingTime = computed(() => frontmatter.value.readingTime || 1);
</script>

<template>
  <header class="article-header" :class="{ 'is-post': props.isPost }">
    <div v-if="props.isPost" class="post-nav">
      <a class="back-to-posts" :href="withBase('/articles')">
        <span aria-hidden="true">←</span> 所有文章
      </a>
      <a
        v-if="categoryLink"
        class="post-category"
        :href="withBase(categoryLink)"
        >{{ category }}</a
      >
      <span v-else class="post-category">{{ category }}</span>
    </div>
    <p v-else class="article-eyebrow">LIFE & BLOG · {{ date || "JOURNAL" }}</p>

    <h1>{{ title }}</h1>
    <p v-if="subtitle" class="article-subtitle">{{ subtitle }}</p>

    <div v-if="props.isPost" class="post-meta">
      <span class="post-author-name">{{ author }}</span>
      <time v-if="date" :datetime="date">{{ displayDate }}</time>
      <span>阅读约 {{ readingTime }} 分钟</span>
    </div>

    <div v-else-if="tags.length" class="article-meta" aria-label="文章标签">
      <span v-for="tag in tags" :key="tag">{{ tag }}</span>
    </div>

    <figure v-if="frontmatter.headerImage" class="header-image">
      <img
        :src="withBase(frontmatter.headerImage)"
        :alt="title || '文章封面'"
      />
      <figcaption v-if="frontmatter.headerImageCredit">
        <a
          v-if="frontmatter.headerImageCreditLink"
          :href="frontmatter.headerImageCreditLink"
          target="_blank"
          rel="noreferrer"
        >
          {{ frontmatter.headerImageCredit }}
        </a>
        <span v-else>{{ frontmatter.headerImageCredit }}</span>
      </figcaption>
    </figure>
  </header>
</template>

<style scoped>
.article-header {
  margin-bottom: 52px;
  border-bottom: 1px solid var(--yohaku-border);
  padding: 12px 0 44px;
  text-align: left;
}

.article-header.is-post {
  margin-bottom: 24px;
  padding: 0 0 16px;
}

.post-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 8px;
  color: var(--yohaku-neutral-7);
  font-size: 0.8125rem;
}

.post-nav a {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  min-height: 2.75rem;
  color: var(--yohaku-link-color);
  text-decoration: none;
}
.post-nav a:hover {
  color: var(--yohaku-link-hover);
}

.post-meta {
  display: flex;
  flex-wrap: wrap;
  row-gap: 4px;
  margin-top: 8px;
  font-size: 0.8125rem;
  line-height: 1.5;
  color: var(--yohaku-neutral-7);
}

.post-meta > * + *::before {
  margin-inline: 0.5rem;
  content: "·";
}

.post-author-name {
  color: var(--yohaku-neutral-10);
  overflow-wrap: anywhere;
}

.article-eyebrow {
  margin: 0 0 18px;
  font-family: var(--vp-font-family-base);
  font-size: 0.75rem;
  letter-spacing: 0.14em;
  color: var(--yohaku-link-color);
}

h1 {
  max-width: 100%;
  margin: 0;
  font-family: var(--content-container-font-family-base);
  font-size: 1.625rem;
  font-weight: 400;
  line-height: 1.6;
  letter-spacing: normal;
  overflow-wrap: anywhere;
  text-wrap: pretty;
  color: var(--yohaku-neutral-10);
}

.article-subtitle {
  max-width: 42em;
  margin: 12px 0 0;
  font-family: var(--content-container-font-family-base);
  font-size: var(--yohaku-reading-size);
  line-height: var(--yohaku-reading-leading);
  color: var(--yohaku-neutral-7);
}

.article-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 24px;
}

.article-meta span {
  border-radius: 4px;
  background: var(--yohaku-neutral-2);
  padding: 3px 8px;
  font-family: var(--vp-font-family-base);
  font-size: 0.8125rem;
  color: var(--yohaku-neutral-7);
}

.header-image {
  margin: 28px 0 0;
}

.header-image img {
  display: block;
  width: 100%;
  max-height: 440px;
  border-radius: 8px;
  object-fit: cover;
  box-shadow: var(--yohaku-shadow);
}

.header-image figcaption {
  margin-top: 8px;
  font-size: 0.75rem;
  text-align: right;
  color: var(--yohaku-neutral-6);
}

.header-image figcaption a {
  color: inherit;
  text-decoration: none;
}

@media (max-width: 640px) {
  .article-header {
    margin-bottom: 40px;
    padding-bottom: 32px;
  }

  .header-image {
    margin-top: 24px;
  }

  .header-image img {
    max-height: 320px;
  }
}

@media (max-width: 700px) {
  h1 {
    font-size: 1.375rem;
  }
}
</style>
