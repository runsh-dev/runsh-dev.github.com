<script setup lang="ts">
import { computed } from "vue";
import { useData, useRoute } from "vitepress";
import { useSidebar } from "vitepress/dist/client/theme-default/composables/sidebar.js";
import { isPostDetail } from "../../utils/page";
import VPDocAside from "vitepress/dist/client/theme-default/components/VPDocAside.vue";
import VPDocFooter from "vitepress/dist/client/theme-default/components/VPDocFooter.vue";
const { page, theme } = useData();

const route = useRoute();
const { hasSidebar, hasAside, leftAside } = useSidebar();

const postDetail = computed(() => isPostDetail(page.value.relativePath));

const pageName = computed(() =>
  route.path.replace(/[./]+/g, "_").replace(/_html$/, ""),
);
</script>

<template>
  <div
    class="VPDoc page-content"
    :class="{
      'has-sidebar': hasSidebar,
      'has-aside': hasAside,
      'is-post-detail': postDetail,
    }"
  >
    <slot name="doc-top" />
    <div class="container">
      <div v-if="hasAside" class="aside" :class="{ 'left-aside': leftAside }">
        <div class="aside-curtain" />
        <div class="aside-container">
          <div class="aside-content">
            <VPDocAside>
              <template #aside-top><slot name="aside-top" /></template>
              <template #aside-bottom><slot name="aside-bottom" /></template>
              <template #aside-outline-before
                ><slot name="aside-outline-before"
              /></template>
              <template #aside-outline-after
                ><slot name="aside-outline-after"
              /></template>
              <template #aside-ads-before
                ><slot name="aside-ads-before"
              /></template>
              <template #aside-ads-after
                ><slot name="aside-ads-after"
              /></template>
            </VPDocAside>
          </div>
        </div>
      </div>

      <div class="content">
        <div class="content-container">
          <slot name="doc-before" />
          <main class="main">
            <Content
              class="vp-doc"
              :class="[
                pageName,
                theme.externalLinkIcon && 'external-link-icon-enabled',
              ]"
            />
          </main>
          <VPDocFooter>
            <template #doc-footer-before
              ><slot name="doc-footer-before"
            /></template>
          </VPDocFooter>
          <slot name="doc-after" />
        </div>
      </div>
    </div>
    <slot name="doc-bottom" />
  </div>
</template>

<style scoped>
.VPDoc {
  padding-block: 32px 96px;
}

@media (min-width: 768px) {
  .VPDoc {
    padding-block: 48px 128px;
  }
}

@media (min-width: 960px) {
  .VPDoc {
    padding-top: 32px;
  }
}

.VPDoc.is-post-detail {
  padding-top: clamp(12px, 3vw, 32px);
  font-size: var(--yohaku-reading-size);
}

.container {
  display: flex;
  max-width: none;
  font-family: var(--vp-font-family-base), serif;
}

.content {
  flex: 1;
  min-width: 0;
  position: relative;
  font-family: var(--content-container-font-family-base), serif;
}

@media (min-width: 1280px) {
  .aside:has(.VPDocAsideOutline.has-outline) {
    display: block;
  }
}

.aside {
  position: relative;
  display: none;
  order: 1;
  flex: 0 0 256px;
  padding-left: 32px;
}

.left-aside {
  order: -1;
  padding-left: unset;
  padding-right: 32px;
}

.aside-container {
  position: fixed;
  top: 0;
  padding-top: calc(
    var(--vp-nav-height) + var(--vp-layout-top-height, 0px) +
      var(--vp-doc-top-height, 0px) + 32px
  );
  width: 224px;
  height: 100vh;
  overflow-x: hidden;
  overflow-y: auto;
  scrollbar-width: none;
}

.aside-container::-webkit-scrollbar {
  display: none;
}

.aside-curtain {
  position: fixed;
  bottom: 0;
  z-index: 10;
  width: 224px;
  height: 32px;
  background: linear-gradient(transparent, var(--vp-c-bg) 70%);
}

.aside-content {
  display: flex;
  flex-direction: column;
  min-height: calc(
    100vh - (var(--vp-nav-height) + var(--vp-layout-top-height, 0px) + 32px)
  );
  padding-bottom: 32px;
}

.external-link-icon-enabled :is(.vp-doc a[href*='://'], .vp-doc a[target='_blank'])::after
{
  content: "";
  color: currentColor;
}
</style>
