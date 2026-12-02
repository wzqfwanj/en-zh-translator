<script setup>
// 页面根组件：英译中 —— 直接嵌入 Bing 翻译页面，不自行实现翻译能力
import { ref } from "vue";

const translatorUrl = "https://cn.bing.com/translator?from=en&to=zh-Hans";
const loaded = ref(false);
</script>

<template>
  <main>
    <header class="head">
      <div>
        <h1>英译中</h1>
        <p class="sub">内嵌 Bing 翻译页面，英文即时译成中文</p>
      </div>
    </header>

    <!-- 内容区：第三方翻译页面以 iframe 嵌入 -->
    <div class="content">
      <p class="meta">
        <span>
          翻译服务由
          <a :href="translatorUrl" target="_blank" rel="noopener noreferrer">Bing 翻译</a>
          提供
          <span v-if="!loaded">· 正在加载…</span>
        </span>
        <a :href="translatorUrl" target="_blank" rel="noopener noreferrer">在新窗口打开</a>
      </p>

      <div class="embed">
        <iframe
          :src="translatorUrl"
          title="Bing 翻译 · 英译中"
          allow="clipboard-read; clipboard-write"
          @load="loaded = true"
        ></iframe>
      </div>
    </div>
  </main>
</template>

<style scoped>
/* Bing 桌面端页面 body 有 1204px 最小宽度：容器给足宽度，避免 iframe 内部横向滚动 */
main {
  max-width: 1250px;
}

/* 视口不够宽时回到模板的窄栏，让 Bing 走 <800px 的窄屏排版，同样不产生横向溢出 */
@media (max-width: 1249px) {
  main {
    max-width: 760px;
  }
}

.meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 16px;
  justify-content: space-between;
  margin: 0 0 8px;
  color: var(--muted);
  font-size: 12px;
}

.meta a {
  color: var(--muted);
  text-decoration-color: var(--line);
  text-underline-offset: 3px;
}

.meta a:hover {
  color: var(--fg);
  text-decoration-color: var(--fg);
}

.embed {
  height: clamp(560px, 78vh, 900px);
  border: 1px solid var(--line);
  border-radius: 8px;
  overflow: hidden;
}

iframe {
  display: block;
  width: 100%;
  height: 100%;
  border: 0;
}
</style>
